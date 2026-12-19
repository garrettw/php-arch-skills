# Event Store Feeds, Publication, Retention, and Integration Tests

> **When to read:** Implementing or reviewing durable event feeds, projection checkpoints, external publication, ordering, retention, global position caveats, or integration tests.
> For schema, isolation, and conditional append read [event-store-schema-and-append.md](event-store-schema-and-append.md).

## Read Only What You Need

| Task | Read |
|---|---|
| Build durable feeds and consumer checkpoints | [Event History as a Durable Feed](event-store-feeds-and-retention.md#7-event-history-as-a-durable-feed) |
| Build projections atomically with checkpoints | Projection Consumers / Projection Determinism |
| Publish to an external broker, compare outbox vs event feed, translate integration events | Section 8 |
| Define ordering guarantees | Section 9 |
| Govern history lifetime, retention, and stream closure | Section 10 |
| Diagnose global position/checkpoint risks | Section 11 |
| Plan integration tests for concurrency, publication, and restarts | Section 12 |

## Projection Determinism and External Data

Projections derive query-friendly state from events. They must be rebuildable and deterministic.

- Projection transformations must not perform external I/O.
- Projection persistence belongs in infrastructure.
- Asynchronous consumers must handle duplicate delivery.
- Rebuilding a projection must not repeat external side effects.
- Synchronous and asynchronous projection updates are separate product decisions.
- A projection used for command decisions must retain its event position and participate in conditional append validation.
- Projection updates and their processing checkpoints should be committed atomically when they share a transactional database.

External data needed for a decision must be captured in the event at decision time. Never let replay depend on mutable external APIs or current infrastructure state.

Emails, webhooks, payments, and other external effects belong in reactors or process managers. Use reliable publication mechanisms and make consumers idempotent. For delivery guarantees see the `reliable-messaging` skill.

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

A stream is a consistency/read boundary, not automatically a lifetime container. Decide deliberately between long-lived streams and streams scoped to a business period or process.

When a period closes and late changes must be governed, record an explicit closing fact such as `PeriodClosed` and define how late events are handled. Do not rely only on an application convention or a projection cutoff.

- Per-period streams can bound query and reconstruction cost, but they complicate cross-period invariants and global reporting.
- Long-lived streams keep continuity, but queries and snapshots must be designed for growing history.
- Summary events are business facts; snapshots are derived optimizations. Neither replaces authoritative history by itself.

Archival must preserve provenance, event order, checkpoints, rebuild/audit access, and the ability to apply later corrections.

Do not apply message-queue cleanup semantics to authoritative event history. See [corrections-and-schema-evolution.md](corrections-and-schema-evolution.md) for correction procedures and legal retention caveats.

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
