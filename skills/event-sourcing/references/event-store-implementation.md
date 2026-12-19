# Event Store Implementation

A specialized event-store product is not mandatory. An append-only relational table can implement Event Sourcing, provided it supports the persistence, ordering, retrieval, and concurrency guarantees required by the chosen consistency model.

The event store is also more than a persistence mechanism. Its immutable event history can serve as the durable source for projections, internal capabilities, and external integration feeds.

There are two common persistence approaches:

1. **Stream-oriented persistence:** Retrieves events by stream and appends using expected stream versions. Natural for aggregate-based Event Sourcing.
2. **Query-oriented persistence:** Retrieves events using dynamic queries and appends conditionally against the history since a supplied position. Natural for Command-Context Consistency and Dynamic Consistency Boundaries.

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

A MySQL/MariaDB equivalent (InnoDB) is shown below. MySQL has no array type, so tags move to a child table; use `LONGBLOB` instead of `JSON` if the payload must stay opaque bytes. `CHAR(36)` holds a text UUID; `BINARY(16)` is more compact. MariaDB treats `JSON` as an alias for `LONGTEXT` with JSON validation.

```sql
CREATE TABLE events (
    position       BIGINT NOT NULL AUTO_INCREMENT,
    event_id       CHAR(36) NOT NULL,
    stream_id      VARCHAR(150) NOT NULL,
    stream_version INT NOT NULL,
    event_type     VARCHAR(150) NOT NULL,
    schema_version INT NOT NULL DEFAULT 1,
    payload        JSON NOT NULL,
    metadata       JSON NOT NULL,
    recorded_at    DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),

    PRIMARY KEY (position),
    UNIQUE KEY events_event_id_unique (event_id),
    UNIQUE KEY events_stream_version_unique (stream_id, stream_version)
) ENGINE=InnoDB;

CREATE TABLE event_tags (
    event_position BIGINT NOT NULL,
    tag            VARCHAR(150) NOT NULL,

    PRIMARY KEY (event_position, tag),
    KEY event_tags_tag_idx (tag),
    CONSTRAINT event_tags_event_fk FOREIGN KEY (event_position)
        REFERENCES events (position) ON DELETE CASCADE
) ENGINE=InnoDB;
```

On MySQL 8.0.17+, a JSON array column with a multi-valued index is an alternative to the tag table; MariaDB has no multi-valued JSON index, so use the tag table or a generated column for scalar lookups. `DATETIME(6)` stores no zone and avoids the 2038 limit of `TIMESTAMP`; set the session time zone to UTC (or write UTC explicitly) so `CURRENT_TIMESTAMP(6)` and application values agree. Write `metadata` explicitly on insert (for example `'{}'`) rather than depending on a JSON column default, which differs across versions.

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

The same is true of MySQL/MariaDB `AUTO_INCREMENT` values. InnoDB allocates them before commit, and multi-row inserts (especially with interleaved auto-increment lock mode) can reserve values in an order different from both insertion and commit order.

If global positions are used as durable subscription checkpoints or consistency watermarks, the store must guarantee safe ordering and visibility semantics.

See the query-oriented implementation below for one simple transactional event-log head.

## 2. Query-Oriented Event Store

For CCC/DCB, commands query the historical facts relevant to their decisions and append events only when the relevant history has not changed since the query.

The event store needs to support:

- Reading events matching a query.
- Returning event sequence positions and a consistent high watermark.
- Appending one or more events atomically.
- Conditionally appending only when no matching event has appeared after a supplied position.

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

## 3. Minimal Query-Oriented Relational Schema

A globally sequenced append-only log can begin with two tables. PostgreSQL and MySQL/MariaDB versions follow.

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
    stream_id      VARCHAR(150),
    stream_version INT,
    event_type     VARCHAR(150) NOT NULL,
    schema_version INT NOT NULL DEFAULT 1,
    payload        BYTEA NOT NULL,
    tags           TEXT[] NOT NULL DEFAULT '{}',
    metadata       JSONB NOT NULL DEFAULT '{}',
    recorded_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE UNIQUE INDEX events_stream_version_unique
    ON events (stream_id, stream_version)
    WHERE stream_id IS NOT NULL
      AND stream_version IS NOT NULL;

CREATE INDEX events_type_position_idx
    ON events (event_type, position);

CREATE INDEX events_tags_idx
    ON events USING GIN (tags);
```

MySQL/MariaDB equivalent:

```sql
CREATE TABLE event_log_head (
    id               TINYINT UNSIGNED NOT NULL PRIMARY KEY,
    current_position BIGINT NOT NULL
) ENGINE=InnoDB;

INSERT INTO event_log_head (id, current_position)
VALUES (1, 0);

CREATE TABLE events (
    position       BIGINT NOT NULL,
    event_id       CHAR(36) NOT NULL,
    stream_id      VARCHAR(150) NULL,
    stream_version INT NULL,
    event_type     VARCHAR(150) NOT NULL,
    schema_version INT NOT NULL DEFAULT 1,
    payload        LONGBLOB NOT NULL,
    metadata       JSON NOT NULL,
    recorded_at    DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),

    PRIMARY KEY (position),
    UNIQUE KEY events_event_id_unique (event_id),
    UNIQUE KEY events_stream_version_unique (stream_id, stream_version),
    KEY events_type_position_idx (event_type, position)
) ENGINE=InnoDB;

CREATE TABLE event_tags (
    event_position BIGINT NOT NULL,
    tag            VARCHAR(150) NOT NULL,

    PRIMARY KEY (event_position, tag),
    KEY event_tags_tag_idx (tag),
    CONSTRAINT event_tags_event_fk FOREIGN KEY (event_position)
        REFERENCES events (position) ON DELETE CASCADE
) ENGINE=InnoDB;
```

Notes for the MySQL/MariaDB version:

- No partial index is needed: both databases allow multiple `NULL` values in a `UNIQUE` index, so the optional stream columns behave as intended.
- PostgreSQL's array `tags` column and GIN index become the `event_tags` child table. The `event_tags_tag_idx` index supports tag lookups.
- Use `JSON` for queryable metadata; use `LONGBLOB` or `LONGTEXT` for an opaque payload. PostgreSQL `BYTEA` maps to `LONGBLOB`, and `JSONB` maps to `JSON` (MariaDB stores `JSON` as validated text).
- A `CHECK (id = 1)` constraint is enforced in MySQL 8.0.16+ and MariaDB 10.2+. On older MySQL versions, enforce the singleton row in application code or a trigger.
- MySQL cannot index JSON paths directly. If metadata or a JSON tag array must be indexed, add a generated column and index it, or use a multi-valued index on MySQL 8.0.17+.

The `stream_id` and `stream_version` columns are optional. They are used when the domain requires stream-oriented reconstruction or per-stream concurrency. Query-oriented implementations do not inherently need them.

The payload is stored as bytes so the event store does not need to understand its contents.

Tags are available for more selective queries when needed. A type-only implementation may use an empty tag collection.

The `event_log_head` row establishes a globally serialized append position.

Every append transaction must acquire and hold this row's lock until commit. Positions are assigned transactionally while this lock is held.

This deliberately serializes writes. It is a correctness-first starting implementation, not an ideal architecture for every throughput requirement.

### Enforce Append-Only Access

Do not rely only on application conventions to protect historical data.

For example:

```sql
REVOKE UPDATE, DELETE ON events FROM app_user;
```

MySQL/MariaDB use account-and-database scoped grants, for example `REVOKE UPDATE, DELETE ON app_db.events FROM 'app_user'@'%';`.

Use a database role with only the permissions required by the application.

Do not grant unrestricted table modification permissions to application code.

## Event Identity and Metadata

Every persisted event should have a stable identity and sufficient metadata to support reconstruction, auditing, correlation, and reliable delivery.

Distinguish the event envelope from the event payload:

**Event envelope:**

- `event_id`: A globally unique, immutable identifier. Use it as the stable identity for deduplication and idempotent consumers.
- `event_type`: A stable logical identifier for the business event. Avoid making persisted event identity dependent on PHP class names that may change during refactoring.
- `schema_version`: The version of the event payload schema, used for upcasting and historical compatibility.
- `position`: The event's sequence position, or its stream version in stream-oriented implementations.
- `recorded_at`: When the event was persisted.
- `occurred_at`: Optionally, when the represented business fact actually occurred, particularly when recording can happen later than the occurrence.

**Event metadata:**

Consider including:

- `correlation_id`: Groups events and operations belonging to the same request or business workflow.
- `causation_id`: Identifies the event or command that directly caused this event.
- `actor`: Identifies the user, service, or system responsible for the decision when auditability requires it.
- `source`: Identifies the originating system or integration when relevant.
- Trace or diagnostic identifiers when useful for operational observability.

The event payload contains the business facts necessary to reconstruct state and make future decisions. Metadata describes the event's identity, provenance, and processing context.

Do not use timestamps as a substitute for event ordering. Use the authoritative sequence position or stream version for ordering and concurrency.

Keep sensitive information out of metadata unless required. Event identity and correlation information should be stable across retries and duplicate deliveries.

## 4. Reading a Consistent Event History

A command must obtain its event data and high watermark from the same consistent database snapshot.

For the simple PostgreSQL implementation, use a `REPEATABLE READ` transaction:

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

For MySQL/MariaDB, start a consistent snapshot explicitly, because a plain `START TRANSACTION` establishes the InnoDB snapshot lazily on the first consistent read:

```sql
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;
START TRANSACTION WITH CONSISTENT SNAPSHOT;

SELECT current_position
FROM event_log_head
WHERE id = 1;

SELECT position, event_id, event_type,
       schema_version, payload, metadata
FROM events
WHERE position <= :high_watermark
  AND event_type IN (:event_types)
ORDER BY position;

COMMIT;
```

MySQL/MariaDB have no array parameters, so expand the type list into placeholders. Tags come from the `event_tags` table when the query needs them. InnoDB's `REPEATABLE READ` gives a snapshot to plain `SELECT` statements, but locking reads (`SELECT ... FOR UPDATE`) and writes read the latest committed data and may take gap locks. Do not rely on a snapshot for the append path.

The high watermark is the position visible in that snapshot, not the position of the last matching event.

A command may match no events and still needs a high watermark.

For multiple or chained reads, capture the watermark before the first read and use it consistently throughout construction of the command context.

A global position must never be interpreted as proof of causal ordering between independent events. It establishes a well-defined serialization order.

**Isolation matters.** Use a `REPEATABLE READ` (or stronger) consistent snapshot for reading the high watermark and matching events. Use `READ COMMITTED` for the lock-then-check append transaction so the validation query sees commits that completed before the lock was acquired. Do not mix snapshot levels or read a watermark outside the snapshot that produced the event data: an inconsistent read can admit a decision based on stale facts.

In MySQL/MariaDB, set the isolation level per transaction before beginning it (`SET TRANSACTION ISOLATION LEVEL READ COMMITTED; START TRANSACTION;`). `READ COMMITTED` also avoids the gap locks that InnoDB takes for many `REPEATABLE READ` locking reads, reducing deadlock risk on the serialized append path. Plan for `innodb_lock_wait_timeout` and deadlock retries either way.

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
- In MySQL/MariaDB, `SELECT ... FOR UPDATE` on the singleton head row provides the same serialization. Expand `ANY(:relevant_event_types)` into an `IN (...)` list, and keep the transaction short because it holds an InnoDB row lock until commit.
- Make every append path use the same head-row locking protocol.
- Validate the conditional query after acquiring the lock.
- Insert the entire event batch and update the head in the same transaction.
- Roll back the complete operation on conflict or failure.
- Assign positions based on the locked head value.

Do not perform the validation query before acquiring the lock.

Do not allow another write path to bypass the lock.

The lock serializes append operations. Once a transaction owns it, no other conforming append can insert a relevant event until the transaction commits.

The head-row update and inserted events commit together. Therefore, positions represent a well-defined committed append order.

### Performance Trade-Off

A single global append lock limits concurrent write throughput.

It is useful because it makes correctness easy to establish and reason about. It can be entirely adequate for relatively low-volume business applications.

When contention becomes measurable, consider a more sophisticated implementation that preserves the same guarantees.

Do not remove the lock or replace it with an ordinary sequence without proving that event ordering and conditional append semantics remain correct.

Alternatives include carefully designed serializable transactions, predicate-locking strategies, or finer-grained consistency mechanisms. These require explicit concurrency analysis and integration tests.

## 6. Query Semantics

A DCB-compatible query may filter by event types and tags.

Multiple query items are combined with OR semantics. Within a query item, event types and tags are combined according to the DCB specification.

For a simple event-type-only query:

```sql
SELECT position, event_type, payload
FROM events
WHERE position <= :high_watermark
  AND event_type = ANY(:event_types)
ORDER BY position;
```

For a query involving tags, add the appropriate tag conditions (on MySQL/MariaDB, join `event_tags` and expand the type filter into `IN (...)`).

Do not introduce JSON payload inspection as a default requirement.

Type-only queries allow the store to keep the payload opaque.

For the formal query-item and append-condition semantics, follow the [DCB specification](https://dcb.events/specification/).

## 7. Event History as a Durable Feed

The authoritative event history can serve as a durable feed for internal capabilities and external systems.

An event store does not need to publish messages itself. A background consumer can read committed events and forward selected events to other systems.

Each consumer maintains its own durable checkpoint.

For example:

- An order-status projection maintains its own position.
- An inventory integration feed maintains a separate position.
- A reporting projection maintains another position.

Advancing one consumer's checkpoint must not affect any other consumer.

### Consumer Checkpoints

A minimal checkpoint table:

```sql
CREATE TABLE consumer_checkpoints (
    consumer_name VARCHAR(150) PRIMARY KEY,
    last_position BIGINT NOT NULL DEFAULT 0,
    updated_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

MySQL/MariaDB equivalent:

```sql
CREATE TABLE consumer_checkpoints (
    consumer_name VARCHAR(150) NOT NULL PRIMARY KEY,
    last_position BIGINT NOT NULL DEFAULT 0,
    updated_at    DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6)
        ON UPDATE CURRENT_TIMESTAMP(6)
) ENGINE=InnoDB;
```

In the checkpoint SQL below, replace PostgreSQL `now()` with `CURRENT_TIMESTAMP(6)` on MySQL/MariaDB. `SELECT ... FOR UPDATE` works on both; `SKIP LOCKED` requires MySQL 8.0+ or MariaDB 10.6+, so older versions need a lease/claim column or a single-worker lock instead.

A consumer reads events after its checkpoint in event-position order:

```sql
SELECT *
FROM events
WHERE position > :last_position
ORDER BY position
LIMIT :batch_size;
```

When the consumer filters event types, it must still advance its checkpoint over the entire scanned range, including events that do not match its filter.

Otherwise, it may repeatedly scan the same irrelevant events.

Use a stable consumer identity across restarts.

A new consumer needs an explicit starting policy:

- Start at position zero to replay the available history.
- Start at a recorded registration watermark to receive only subsequent events.
- Start at another approved position when a migration or backfill requires it.

Do not assume all new consumers should replay the complete history. Replaying events that trigger external actions can repeat business effects.

### Projection Consumers

A projection consumer should persist its derived changes and checkpoint atomically whenever both reside in the same transactional database.

The processing sequence is:

1. Read a batch after the last committed checkpoint.
2. Apply the events to the projection.
3. Advance the checkpoint to the end of the scanned batch.
4. Commit projection changes and checkpoint together.

Conceptually:

```sql
BEGIN;

-- Lock/read the consumer checkpoint.
SELECT last_position
FROM consumer_checkpoints
WHERE consumer_name = :consumer_name
FOR UPDATE;

-- Read the next batch and apply its projection changes.

-- Advance only after successfully applying the batch.
UPDATE consumer_checkpoints
SET last_position = :batch_end_position,
    updated_at = now()
WHERE consumer_name = :consumer_name;

COMMIT;
```

The event read may happen outside this transaction because the source events are immutable. The projection changes and checkpoint update must still be one atomic destination-side operation.

If the transaction fails, neither the projection updates nor the checkpoint advance should persist.

If projection state and checkpoints cannot share a transaction, use idempotent projection updates and a reliable recovery strategy. Never advance the checkpoint before the corresponding state changes are safely applied.

### PHP Worker Lifecycle

Long-running projection and feed workers need operational care beyond the checkpoint logic:

- Process bounded batches inside short transactions; do not hold one transaction open for the whole run.
- Clear the ORM/EntityManager (or equivalent) between batches, release references, and reconnect or recycle database connections according to your framework and proxy behavior.
- Handle memory growth and shutdown signals deliberately so the current batch commits or rolls back cleanly and the checkpoint is not advanced prematurely.
- Record failures with consumer name and position; expose lag and retry metrics.
- Avoid dispatching external side effects during replay or catch-up.
- Verify the actual worker semantics of Symfony Messenger, Laravel queues/Octane, Ecotone, or Patchlevel for your versions before relying on them.

### Rebuilding Projections

A projection can be discarded and rebuilt from the authoritative event history.

A new projection generation or temporary table can be populated while the existing projection remains available. Once rebuilding completes and the result is validated, switch readers to the new generation.

Never let a projection rebuild automatically trigger external side effects.

## 8. External Event Publication

Publishing events to an external message broker is a separate responsibility from persisting events in the authoritative event store.

A feed can:

1. Load its checkpoint.
2. Read new events in sequence order.
3. Filter or translate the events it needs.
4. Publish the corresponding integration messages.
5. Advance its checkpoint after successful publication.

Example:

```php
$position = $positions->load('inventory');

foreach ($eventStore->readAfter($position, limit: 100) as $record) {
    if ($record->type === 'OrderPlaced') {
        $message = $translator->toIntegrationMessage($record);

        $bus->publish($message);
    }

    // Save after publishing or deliberately skipping this record.
    $positions->save('inventory', $record->position);
    $position = $record->position;
}
```

The feed must advance over every scanned event, including events it deliberately filters out.

### At-Least-Once Delivery

There is still a failure window between external publication and checkpoint persistence.

If the broker accepts the message but the feed crashes before saving its checkpoint, the event will be published again after recovery.

This is at-least-once delivery.

Do not save the checkpoint before publishing. Doing so can lose a message if the process crashes between checkpoint persistence and broker publication.

Use:

- Stable event IDs.
- Durable broker acknowledgments.
- Idempotent consumers.
- Consumer-side deduplication where necessary.
- Explicit retry and failure-handling policies.

Do not claim exactly-once end-to-end delivery merely because the event store has unique event IDs or the broker supports idempotent producers.

### Event Feeds Versus Transactional Outboxes

When the event store is authoritative, the event history can serve as the durable publication source.

There is no need to create a second outbox record for every business fact merely to ensure that it is eventually published.

However, the Transactional Outbox Pattern remains appropriate when:

- Conventional database persistence is authoritative.
- A transaction must atomically update application data and record an integration message.
- A separately governed integration message must be durably persisted.
- An external delivery contract needs its own immutable payload or version independent of internal domain events.

An outbox may also be useful downstream of an event feed when an integration service needs to persist a translated message before delivering it through another infrastructure boundary.

The event store and outbox are complementary when they have distinct responsibilities. Avoid using an outbox merely to duplicate authoritative domain events without a clear need.

### Domain Events Versus Integration Events

Do not automatically publish every internal domain event to external systems.

An internal event may expose:

- Implementation details.
- Internal identifiers.
- Sensitive information.
- Domain structures that should not become public contracts.
- Semantics that may evolve independently of external consumers.

Use an anti-corruption or translation layer when external systems require a different message contract.

The feed can read a domain event and produce an integration event:

`OrderPlaced` → `SalesOrderSubmitted`

The integration message should have its own versioning and compatibility policy.

The translation must be deterministic for a given historical event and its recorded data. If a transformation requires external information, capture the necessary result or versioned configuration rather than relying on mutable external state during replay.

## 9. Ordering Guarantees

The event store must provide the ordering guarantee required by its consumers.

A global event position establishes a serialization order within the event log. This does not necessarily imply a causal relationship between independent events.

Consider:

- Events for one order.
- Events for a different order.
- An inventory adjustment unrelated to either order.

A global sequence may order all three, but that does not mean the first event caused the second or that the third must be processed after them for business correctness.

### External Ordering

A broker may partition messages by a key such as aggregate ID, account ID, or order ID.

This can preserve order within a partition while allowing independent partitions to process concurrently.

If the business requires global ordering, use a publication and broker strategy that explicitly preserves it. Do not assume multiple concurrent feed workers will preserve global order.

For many domains, per-aggregate or per-business-entity order is sufficient.

Include stream identifiers and stream versions when consumers need to detect gaps or enforce per-stream ordering.

## 10. Durable History and Retention

An authoritative event history should not be treated as a transient message queue.

Publishing an event does not make it disposable.

A consumer's successful processing checkpoint does not authorize deleting the source event.

The full history may be needed for:

- Rebuilding projections.
- New consumers.
- Temporal queries.
- Auditing.
- Historical corrections.
- Debugging.
- Reprocessing after a bug fix.

Any archival, retention, or deletion policy must account for these requirements and the application's legal obligations.

### Stream Lifetimes and Closing the Books

A stream is a consistency/read boundary, not automatically a lifetime container. Decide deliberately between long-lived streams and streams scoped to a business period or process. When a period closes and late changes must be governed, record an explicit closing fact such as `PeriodClosed` and define how late events are handled; do not rely only on an application convention or a projection cutoff.

- Per-period streams can bound query and reconstruction cost, but they complicate cross-period invariants and global reporting.
- Long-lived streams keep continuity, but queries and snapshots must be designed for growing history.
- Summary events are business facts; snapshots are derived optimizations. Neither replaces authoritative history by itself.

Archival must preserve provenance, event order, checkpoints, rebuild/audit access, and the ability to apply later corrections. An archive is not a license to apply message-queue cleanup semantics. See [corrections-and-schema-evolution.md](corrections-and-schema-evolution.md) for correction procedures and legal retention caveats.

Do not apply message-queue cleanup semantics to authoritative event history.

## 11. Global Position Caveat

Do not assume PostgreSQL `BIGSERIAL` or sequence values represent transaction commit order.

Sequence values are allocated independently of transaction commit. A transaction that obtains an earlier sequence value can commit after a transaction that obtained a later value.

MySQL/MariaDB `AUTO_INCREMENT` has the same flaw: InnoDB reserves values before commit, so an earlier value can become visible after a later one. Multi-row inserts and interleaved auto-increment lock mode can also allocate values out of statement order.

If consumers advance durable checkpoints based on position, this can cause events to be skipped.

The transactional event-log head described above avoids this by serializing appends and assigning positions while holding a lock until commit.

Other implementations can use different mechanisms, but they must demonstrate equivalent safe ordering and checkpoint behavior.

## 12. Integration Tests

Test the actual database and messaging semantics.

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
- A crash after message publication but before checkpoint persistence produces a duplicate, not message loss.
- External consumers correctly handle duplicate event IDs.
- A newly registered consumer follows its selected replay or live-only policy.
- Multiple feed workers cannot silently violate required event ordering.

Sequential unit tests cannot prove conditional-append correctness or reliable external delivery. Deliberately interleave concurrent transactions and simulate process failures.

## Further Reading

- [PostgreSQL Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html)
- [MySQL InnoDB Transaction Isolation Levels](https://dev.mysql.com/doc/refman/8.0/en/innodb-transaction-isolation-levels.html)
- [MySQL InnoDB AUTO_INCREMENT Lock Modes](https://dev.mysql.com/doc/refman/8.0/en/innodb-auto-increment-handling.html)
- [MariaDB Transaction Isolation Levels](https://mariadb.com/kb/en/set-transaction/)
