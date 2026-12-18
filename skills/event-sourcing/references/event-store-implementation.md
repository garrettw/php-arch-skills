# Event Store Implementation

A specialized event-store product is not mandatory. An append-only relational table can implement Event Sourcing, provided it supports the persistence, ordering, retrieval, and concurrency guarantees required by the chosen consistency model.

There are two common implementation approaches:

1. Stream-oriented persistence for aggregate-based Event Sourcing.
2. Query-oriented persistence for command-context consistency and Dynamic Consistency Boundaries.

Do not force one model onto the other.

## 1. Stream-Oriented Event Store

For aggregate-based Event Sourcing, the event store typically:

- Retrieves events by stream ID.
- Orders events by stream version.
- Appends events with an expected stream version.
- Rejects writes when another writer has changed the stream.

### Example PostgreSQL Schema

```sql
CREATE TABLE events (
    position       BIGINT NOT NULL,
    event_id       UUID NOT NULL UNIQUE,
    stream_id      VARCHAR(150) NOT NULL,
    stream_version INT NOT NULL,
    event_type     VARCHAR(150) NOT NULL,
    schema_version INT NOT NULL DEFAULT 1,
    payload        JSONB NOT NULL,
    tags           TEXT[] NOT NULL DEFAULT '{}',
    metadata       JSONB NOT NULL DEFAULT '{}',
    recorded_at    TIMESTAMPTZ NOT NULL DEFAULT now(),

    PRIMARY KEY (position),
    UNIQUE (stream_id, stream_version)
);

CREATE INDEX events_stream_idx
    ON events (stream_id, stream_version);
```

The unique `(stream_id, stream_version)` constraint prevents two writers from successfully appending different events at the same stream version.

An optimistic append:

```php
$events = $eventStore->readStream($streamId);
$expectedVersion = $events->version();

$newEvents = $aggregate->handle($command);

$eventStore->appendToStream(
    streamId: $streamId,
    expectedVersion: $expectedVersion,
    events: $newEvents,
);
```

On a concurrency conflict, reload the stream, reconstruct the aggregate, and re-evaluate the command.

Never blindly retry an append using stale events.

### Global Positions Require Separate Attention

A stream version provides a well-defined order within an individual stream.

A global position is a separate concern, particularly for subscriptions and projections consuming events across streams.

Do not assume a PostgreSQL sequence or `BIGSERIAL` value represents transaction commit order. Sequence values are allocated independently of transaction commit and can become visible out of order.

If global positions are used as durable subscription checkpoints or as part of consistency validation, the store must guarantee that their ordering and visibility semantics are safe.

See the query-oriented implementation below for a simple transactional event-log head.

## 2. Query-Oriented Event Store

For CCC/DCB, commands query the historical facts relevant to their decisions and append events only when the relevant history has not changed since the query.

The event store needs to support:

- Reading events matching a query.
- Returning sequence positions with events.
- Appending one or more events atomically.
- Conditionally appending only when no matching event has appeared after a supplied sequence position.

The event store does not need to deserialize domain payloads when queries use only event types and tags.

### Conceptual Interface

```php
interface QueryableEventStore
{
    public function read(
        EventQuery $query,
    ): EventBatch;

    public function append(
        array $events,
        AppendCondition $condition,
    ): void;
}
```

`EventBatch` contains the matching events and the high watermark representing the consistent read position.

`AppendCondition` describes the query that must not match any event after that position.

The exact PHP interfaces are application-specific. The important requirement is equivalent behavior, not particular method names.

See [the DCB specification](https://dcb.events/specification/) for the formal event-store contract.

## 3. Minimal Query-Oriented PostgreSQL Schema

A globally sequenced append-only log can begin with two tables.

```sql
CREATE TABLE event_log_head (
    id               SMALLINT PRIMARY KEY CHECK (id = 1),
    current_position BIGINT NOT NULL
);

INSERT INTO event_log_head (id, current_position)
VALUES (1, 0);

CREATE TABLE events (
    position       BIGINT PRIMARY KEY,
    event_id       UUID NOT NULL UNIQUE,
    event_type     VARCHAR(150) NOT NULL,
    schema_version INT NOT NULL DEFAULT 1,
    payload        BYTEA NOT NULL,
    tags           TEXT[] NOT NULL DEFAULT '{}',
    metadata       JSONB NOT NULL DEFAULT '{}',
    recorded_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX events_type_position_idx
    ON events (event_type, position);

CREATE INDEX events_tags_idx
    ON events USING GIN (tags);
```

The payload is stored as bytes so the event store does not need to understand its contents.

Tags are available for more selective queries when needed. Initially, a type-only implementation may use an empty tag collection.

The `event_log_head` row establishes a globally serialized append position.

Every append transaction must acquire and hold this row's lock until commit. Positions are assigned transactionally while this lock is held.

This deliberately serializes writes. It is a simple starting implementation, not an ideal architecture for every throughput requirement.

### Enforce Append-Only Access

Do not rely only on application conventions to protect historical data.

For example:

```sql
REVOKE UPDATE, DELETE ON events FROM app_user;
```

Use a database role with only the permissions required by the application.

Do not grant unrestricted table modification permissions to application code.

## 4. Reading a Consistent Event History

A command must obtain its event data and high watermark from the same consistent database snapshot.

For the simple PostgreSQL implementation, use a `REPEATABLE READ` read transaction:

```sql
BEGIN TRANSACTION ISOLATION LEVEL REPEATABLE READ;

SELECT current_position
FROM event_log_head
WHERE id = 1;

SELECT position, event_id, event_type,
       schema_version, payload, tags, metadata
FROM events
WHERE position <= :high_watermark
  AND event_type = ANY(:event_types)
ORDER BY position;

COMMIT;
```

The high watermark is the position visible in that snapshot, not the position of the last matching event.

A command may match no events and still needs a high watermark.

For multiple or chained reads, capture the watermark before the first read and use it consistently throughout construction of the command context.

## 5. Atomic Conditional Append

A simple correct implementation can use the singleton `event_log_head` row to serialize appends.

The append transaction:

1. Acquires the head-row lock.
2. Checks whether any event matching the consistency query has appeared after the command's high watermark.
3. Rejects the append if a matching event exists.
4. Assigns new positions.
5. Inserts the events.
6. Updates the head position.
7. Commits, releasing the lock.

Conceptual SQL:

```sql
BEGIN;

-- Acquire the global append lock.
SELECT current_position
FROM event_log_head
WHERE id = 1
FOR UPDATE;

-- Check the command's consistency condition.
SELECT 1
FROM events
WHERE position > :after_position
  AND event_type = ANY(:relevant_event_types)
LIMIT 1;

-- If a row exists, ROLLBACK and report a conflict.

-- Otherwise, assign positions after the locked head,
-- insert the entire event batch, and update the head.

UPDATE event_log_head
SET current_position = :new_position
WHERE id = 1;

COMMIT;
```

The example illustrates the required ordering. The actual implementation must:

- Use `READ COMMITTED` for the lock-then-check transaction so the subsequent validation query sees commits that completed before the lock was acquired.
- Make every append path use the same head-row locking protocol.
- Validate the conditional query after acquiring the lock.
- Insert the entire event batch and update the head in the same transaction.
- Roll back the complete operation on conflict or failure.
- Assign positions based on the locked head value.

Do not perform the validation query before acquiring the lock.

Do not allow another write path to bypass the lock.

The lock serializes append operations, so once a transaction owns it, no other conforming append can insert a relevant event until the transaction commits.

The head-row update and inserted events commit together. Therefore, positions represent a well-defined committed append order.

This avoids the late-commit problem associated with independently allocated sequence values.

### Performance Trade-Off

A single global append lock limits concurrent write throughput.

It is useful because it makes correctness easy to establish and reason about.

It can be entirely adequate for relatively low-volume business applications.

When contention becomes measurable, consider a more sophisticated implementation that preserves the same guarantees.

Do not remove the lock or replace it with an ordinary sequence without proving that event ordering and conditional append semantics remain correct.

Alternatives include carefully designed serializable transactions, predicate-locking strategies, or finer-grained consistency mechanisms. These require explicit concurrency analysis and integration tests.

## 6. Query Semantics

A DCB-compatible query may filter by event types and tags.

Multiple query items are combined with OR semantics.

For a simple event-type-only query:

```sql
SELECT position, event_type, payload
FROM events
WHERE position <= :high_watermark
  AND event_type = ANY(:event_types)
ORDER BY position;
```

For a query involving tags, add the appropriate tag conditions.

Do not introduce JSON payload inspection as a default requirement.

Type-only queries allow the store to keep the payload opaque.

For the formal query-item and append-condition semantics, follow the [DCB specification](https://dcb.events/specification/).

## 7. Polling and Subscriptions

A projection or reactor can poll the event log using its durable checkpoint.

Conceptually:

```sql
SELECT *
FROM events
WHERE position > :last_seen
ORDER BY position
LIMIT :batch_size;
```

With the transactional head-position implementation, positions reflect append commit order, so a consumer can advance its checkpoint without skipping a late-committing event with an earlier allocated position.

A consumer should:

1. Read a batch after its checkpoint.
2. Process the events.
3. Persist projection changes and the new checkpoint transactionally where possible.
4. Resume from the last committed checkpoint after failure.

Delivery should be assumed to be at least once unless stronger guarantees have been explicitly implemented.

Consumers must be idempotent.

## 8. When to Introduce More Infrastructure

Do not begin with every possible event-store feature.

A simple implementation may need only:

- Immutable event records.
- Event types.
- A reliable ordering mechanism.
- A read query.
- An atomic append.
- Conditional append validation.

Add features when requirements justify them:

- Stream IDs and stream versions for aggregate-based persistence.
- Tags for more selective queries.
- Payload indexes for specific query requirements.
- Projections for expensive reads.
- Snapshots for expensive aggregate reconstruction.
- More advanced partitioning and concurrency mechanisms for measured write contention.

See `event-store-optimization.md`.

## 9. Integration Tests

Test the actual database semantics.

At minimum:

- Two writers cannot append incompatible events based on the same stale context.
- An event matching a conditional query causes a conflict.
- An unrelated event does not cause a conflict when the query excludes it.
- A type-only query finds every event of the requested types.
- A batch append is all-or-nothing.
- A failed transaction does not advance the committed head position.
- Concurrent appends cannot produce duplicate or incorrectly ordered positions.
- A projection checkpoint cannot cause an event to be skipped.
- A process restart can safely resume event consumption.

Sequential unit tests cannot prove conditional-append correctness. Deliberately interleave concurrent transactions in integration tests.

## Further Reading

- [PostgreSQL Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html)
