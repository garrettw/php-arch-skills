# Event Store Implementation

A specialized event-store product is not mandatory. An append-only relational table with the right constraints can implement Event Sourcing, provided it supports: appending immutable events; retrieving events in reconstruction order; identifying events and their streams; enforcing the application's concurrency requirements; the queries needed to build command contexts and projections; and subscription or polling for new events.

## Schema (PostgreSQL)

```sql
CREATE TABLE events (
    position       BIGSERIAL PRIMARY KEY,   -- global order: subscription checkpoints
    event_id       UUID NOT NULL UNIQUE,
    stream_id      VARCHAR(150) NOT NULL,
    stream_version INT NOT NULL,
    event_type     VARCHAR(150) NOT NULL,
    schema_version INT NOT NULL DEFAULT 1,
    payload        JSONB NOT NULL,
    metadata       JSONB NOT NULL DEFAULT '{}',
    recorded_at    TIMESTAMPTZ NOT NULL DEFAULT now(),

    -- optimistic concurrency: one event per version per stream
    UNIQUE (stream_id, stream_version)
);
```

The `UNIQUE (stream_id, stream_version)` constraint *is* the expected-version check: two concurrent writers cannot both append at the same version, so one loses and must reload and re-evaluate the command. The `position` column gives projections and reactors a global ordering to checkpoint against.

Enforce append-only at the database level, not just by convention:

```sql
REVOKE UPDATE, DELETE ON events FROM app_user;
```

## Conditional Append (Optimistic Concurrency)

```php
// 1. Load the stream and note its version.
$events = $this->load($streamId);
$expectedVersion = count($events);

// 2. Decide, then append in one transaction.
$this->connection->transactional(function () use ($streamId, $expectedVersion, $newEvents) {
    $version = $expectedVersion;
    foreach ($newEvents as $event) {
        $this->insert($streamId, ++$version, $event); // unique violation => conflict
    }
});
```

On a unique-constraint violation the append fails atomically: reload the stream, re-evaluate the command, and retry. Never blindly re-append a stale decision.

**Never** implement concurrency as a read in one transaction and an unconditional insert in another. The read and the append must be protected as one atomic operation — via the unique constraint, a transaction, locking, or a conditional write.

## Subscriptions / Polling

Projections and reactors consume new events by checkpoint: `SELECT ... WHERE position > :lastSeen ORDER BY position`. Each consumer tracks its own checkpoint durably. Delivery is at-least-once, so consumers must be idempotent (see [reliable-messaging](../../reliable-messaging/SKILL.md)).

## Command-Context Consistency Caveat

The unique `(stream_id, stream_version)` constraint protects aggregate-stream consistency only. Fine-grained command-context consistency — "no events relevant to *this* command changed since I read them," where relevance may span tags, queries, or multiple streams — needs additional mechanisms: event tags with constraint-checked conditional inserts, transactional locks over the queried range, or dedicated indexes with an atomic check at append time. Do not assume an expected-stream-version check covers it.
