# Event Store Optimization

> **When to read:** Diagnosing event-store performance, false conflicts, projection cost, read or append contention, delivery backlog, or planning optimization stages.
> For correctness-first schema and append behavior read [event-store-schema-and-append.md](event-store-schema-and-append.md); for feeds and retention read [event-store-feeds-and-retention.md](event-store-feeds-and-retention.md).

## Read Only What You Need

| Task | Read |
|---|---|
| Diagnose a bottleneck or choose an optimization stage | Guiding Principle, Diagnose the Actual Bottleneck, Progressive Optimization Stages, Benchmarking Guidance |
| Start with minimal event-type queries or narrow them with tags/payload/granular types | Start With Event-Type-Only Queries, Reduce False Conflicts With More Selective Queries |
| Optimize expensive reads with projections or snapshots | Optimize Expensive Reads With Projections, Snapshots Solve a Different Problem |
| Optimize durable feeds, checkpoints, or retention | Event History as a Durable Feed |
| Optimize external publication or ordering/throughput | Reliable External Event Publication, Ordering and Consumer Throughput |
| Tune retries and contention | Retry and Contention Policies |


## Guiding Principle

**Start with the simplest implementation that correctly preserves business facts and protects invariants. Optimize based on measured workload, not hypothetical scale.**

Event Sourcing does not inherently require aggregates, tags, projections, snapshots, specialized databases, or distributed infrastructure.

These are independent mechanisms that solve different problems.

Before introducing them, identify the actual bottleneck:

- Expensive event-history reads.
- Excessive command-context reconstruction.
- False conflicts and repeated retries.
- Slow event appends.
- Slow projection processing.
- Expensive aggregate rehydration.
- External publication backlogs.
- Excessive consumer lag.
- Insufficient storage or operational capacity.

Do not use a solution for one bottleneck to address an unrelated problem.

## 1. Start With Event-Type-Only Queries

When using command-context consistency, begin with event types capable of invalidating each command's decision.

For example, an inventory reservation may query:

- `GoodsReceived`
- `StockReserved`
- `ReservationReleased`
- `StockAdjusted`

The event store can filter by type without inspecting payloads or requiring preassigned tags.

The command processes events for its particular product while the consistency check conservatively includes every event of those types.

### Advantages

- Simple event-store implementation.
- Opaque event payloads.
- No payload-specific indexes.
- No speculative tag design.
- Easy to reason about query completeness.

### Trade-Offs

- Queries may return many irrelevant events.
- Commands may reconstruct more state than necessary.
- Unrelated entities may generate false conflicts.
- Query and conflict costs increase as the matching history grows.

These are performance costs, not correctness problems, provided the query is complete.

Do not narrow a query by omitting an event type that can invalidate the command's decision.

## 2. Optimize Expensive Reads With Projections

If reading and processing historical events becomes expensive, introduce persistent projections.

A projection can maintain precomputed state such as:

- Current inventory per product.
- Order status and balances.
- Account balances.
- Vehicle availability.
- Customer subscription state.
- Lists and summaries for reporting.

Instead of reconstructing the entire history on each query, the application reads the appropriate projection.

### Projections Are Derived Data

A projection is not another independently authoritative representation of the business.

The event history remains the source of truth.

A projection can be discarded and rebuilt from events if:

- Its data becomes corrupted.
- Its transformation logic contains a bug.
- Its schema changes.
- A new query requires a different representation.
- Historical data needs to be reprocessed.

The existence of multiple representations is not inherently a dual-write problem. The important distinction is whether they are independently authoritative or derived from one authoritative history.

### Projection Updates and Checkpoints

A projection consumer must track how far it has processed the event history.

Its projection updates and checkpoint should be committed in the same database transaction whenever possible.

The correct sequence is:

1. Read a batch of events.
2. Apply the events to the projection.
3. Advance the consumer checkpoint.
4. Commit both operations atomically.

If the application crashes before commit, neither operation is persisted. The batch can be processed again.

If the projection update succeeds but checkpoint persistence fails in a separate transaction, the event may be applied twice.

If the checkpoint advances before the projection update succeeds, an event may be skipped permanently.

Where projection state and checkpoints cannot share a transaction, implement idempotent updates and an appropriate recovery mechanism.

See [event-store-feeds-and-retention.md](event-store-feeds-and-retention.md) for the transactional checkpoint pattern.

### Projections Used for Commands

A projection can also provide a command context when reconstructing relevant state from the event history becomes expensive.

However, it must retain the event-log position through which it has been processed.

The command's append condition must reject the operation if relevant events have appeared after that checkpoint.

Without this check, a projection is simply a potentially stale view and cannot safely protect an invariant.

See `command-context-consistency.md`.

## 3. Reduce False Conflicts With More Selective Queries

When complete event-type-only queries generate excessive false conflicts, make them more selective.

Possible mechanisms include:

### Event Tags

Attach domain-specific tags when events are recorded.

Examples:

- `ProductId:123`
- `WarehouseId:5`
- `AccountId:42`

A stock reservation command can then select events relevant to its specific product rather than every inventory event.

Tags make the event store's query operations more selective without requiring it to interpret payloads.

However, tags are decisions made at write time. Incorrect or missing tags can make consistency queries incomplete.

### Indexed Payload Attributes

The event store can index specific fields from event payloads and query using those fields.

This avoids some false conflicts without requiring tags, but it couples query infrastructure to event payload structure.

Schema evolution and index maintenance become additional responsibilities.

Use payload indexes only for demonstrated query requirements.

### More Granular Event Types

Sometimes event types are too broad to support useful queries.

Where business semantics justify it, introduce more specific event types.

Do not split events artificially just to improve indexing. Event granularity must continue to reflect meaningful business decisions.

### Query Completeness Is Non-Negotiable

A more selective query must still include every fact capable of invalidating the command's decision.

An omitted event type, missing tag, or incorrect payload index is a potential correctness defect.

False conflicts may be optimized. Completeness must never be sacrificed.

## 4. Event History as a Durable Feed

The authoritative event history is not merely a place to store data waiting to be processed. It is a durable, replayable source of business facts.

Internal capabilities, projections, and external integration feeds can independently consume the same history.

Each consumer maintains its own checkpoint.

This provides several advantages:

- Consumers can process only the event types relevant to them.
- A slow consumer does not require the event history to discard events already processed by faster consumers.
- A new consumer can replay historical events when appropriate.
- Consumers can recover after failures using their own checkpoints.
- Different projections can derive different representations from the same authoritative facts.

### Avoid Treating Event History Like a Message Queue

A conventional message queue often removes or acknowledges a message after processing.

Authoritative event history has a different responsibility: preserving the facts that happened.

Do not delete an event merely because an integration feed published it or a projection processed it.

The event may still be needed for:

- Projection rebuilding.
- A newly introduced capability.
- Temporal queries.
- Auditing.
- Historical corrections.
- Debugging.
- Reprocessing after a bug fix.

Retention and archival policies must account for these requirements. Make stream lifetime a deliberate modeling choice (long-lived vs per-period/process streams with explicit closure facts).

Preserve provenance, ordering, checkpoints, rebuild access, and correction history when archiving. See [event-store-feeds-and-retention.md](event-store-feeds-and-retention.md).

### Consumer-Specific Checkpoints

Each consumer must maintain its own progress position.

For example:

| Consumer | Responsibility | Checkpoint |
|---|---|---|
| Order projection | Derive current order status | Independent |
| Inventory feed | Publish relevant order events to inventory | Independent |
| Reporting projection | Build reporting tables | Independent |
| Search index | Maintain searchable representations | Independent |

One consumer advancing its checkpoint must not affect another consumer.

A new consumer needs an explicit starting policy:

- Replay from the beginning of available history.
- Start from a recorded registration watermark.
- Start from another explicitly selected position.

Do not assume every new consumer should replay historical events. Replaying events that cause external effects can repeat business operations.

## 5. Reliable External Event Publication

The event history can replace a separate outbox entry as the durable source for publishing authoritative domain events.

A background feed reads relevant records, translates them if necessary, publishes them, and maintains its own checkpoint.

### What Still Requires Infrastructure

Event Sourcing does not eliminate the external delivery problem.

There is still a failure window:

1. The feed publishes an event.
2. The broker accepts it.
3. The feed crashes before saving its checkpoint.
4. The feed restarts and publishes the event again.

This is at-least-once delivery.

The correct recovery behavior is to publish again rather than risk losing an event.

Use:

- Stable event IDs.
- Durable broker acknowledgments.
- Idempotent consumers.
- Consumer-side deduplication where necessary.
- Explicit retry and failure-handling policies.

Do not assume exactly-once delivery end to end merely because the event store has unique event IDs or the broker supports idempotent producers.

### Integration Event Translation

Do not automatically publish every internal domain event externally.

An external system may need a different contract from the internal domain model.

A feed can translate:

`OrderPlaced` → `SalesOrderSubmitted`

This allows internal domain events and external integration messages to evolve independently.

When external messages are derived from historical events, transformations should be deterministic. Do not make historical publication depend on mutable external APIs or current application state.

If an integration requires an immutable published payload or separately managed delivery lifecycle, persist that integration message in an appropriate downstream mechanism.

### When an Outbox Is Still Appropriate

The Transactional Outbox Pattern remains appropriate when:

- Conventional mutable persistence is authoritative.
- A business operation must atomically update a record and enqueue a corresponding integration message.
- A separate integration message must be durably recorded as part of a database transaction.
- An outgoing integration contract requires its own persisted payload and lifecycle.

Do not create an outbox entry merely to duplicate an event already preserved in the authoritative event history without a distinct architectural reason.

See [event-store-feeds-and-retention.md](event-store-feeds-and-retention.md) for the event-feed implementation and delivery guarantees.

## 6. Ordering and Consumer Throughput

A well-defined event position provides a sequence for consumers to follow.

However, a global position establishes a serialization order, not necessarily a causal relationship between independent events.

Before parallelizing consumers, determine the ordering requirements:

- Must all events be processed globally in sequence?
- Is per-stream or per-aggregate ordering sufficient?
- Can unrelated entities be processed concurrently?
- Does the broker preserve order within the selected partition?
- Can multiple workers advance checkpoints safely?

If strict global ordering is required, use a publication strategy that explicitly preserves it.

For many applications, per-aggregate or per-business-entity ordering provides sufficient consistency while allowing unrelated events to be processed concurrently.

Do not assume multiple feed workers will preserve global event order merely because the event store assigns global positions.

## 7. Diagnose the Actual Bottleneck

Measure at least:

| Metric | What It Reveals |
|---|---|
| Events stored per day | Growth rate of the event history |
| Events matched per query | Historical data processing requirements |
| Command-context construction time | Cost of reconstructing decision state |
| Query latency | Database retrieval cost |
| Projection lag | Delay between event persistence and derived read-model availability |
| Conditional append failure rate | Frequency of concurrent conflicting changes |
| Retries per command | Cost of false conflicts or genuine contention |
| Exhausted retries | Commands that cannot complete within the retry policy |
| Append latency | Event persistence cost |
| Lock wait time | Contention in the event-store write path |
| Projection rebuild duration | Recovery and schema-evolution cost |
| Feed publication lag | Delay between event commitment and external delivery |
| Consumer checkpoint age | How far each consumer is behind |
| Duplicate delivery rate | Reliability and idempotency behavior of external publication |

Use production-like data volumes and concurrent workloads when evaluating performance.

A benchmark using one million events in a single process does not establish the performance of a distributed production deployment.

### Interpreting Symptoms

| Symptom | First Optimization to Investigate |
|---|---|
| Read queries scan large histories | Persistent projections or better indexes |
| Command contexts are expensive to reconstruct | Command-side projections |
| Many unrelated commands conflict | More selective consistency queries |
| Payload filtering is expensive | Event tags or indexed metadata |
| Aggregate rehydration is expensive | Snapshots |
| Event appends serialize excessively | More sophisticated concurrency and storage mechanisms |
| Projection rebuilds take too long | Batch processing, indexing, or parallelizable projections |
| External feeds fall behind | Batch publication, more efficient polling, or safe partitioned consumers |
| A projection frequently reprocesses events | Transactional checkpoints or stronger idempotency |

Do not assume a single optimization solves every problem.

## 8. Progressive Optimization Stages

### Stage 1: Minimal Event-Type Queries

Start with:

- Append-only event records.
- Event types.
- A reliable sequence position.
- Event-type queries.
- Atomic conditional appends.
- Bounded conflict retries.

No aggregates, tags, payload indexes, or specialized event-store products are required for this approach.

### Stage 2: Persistent Projections and Durable Feeds

Introduce projections when reads become expensive.

Introduce independent consumer checkpoints for projections and external feeds.

Keep projection state and checkpoints transactionally consistent where possible.

Use the event history as the durable publication source instead of creating duplicate outbox entries for authoritative events.

### Stage 3: Selective Queries

Introduce tags or indexed event attributes when false conflicts or query costs become significant.

Preserve query completeness.

### Stage 4: More Efficient Delivery and Processing

When consumer lag becomes a material problem, consider:

- Batch processing.
- More efficient polling.
- Partitioned consumers.
- Parallel processing of independent streams.
- Reliable broker publication.
- More selective feed queries.
- Improved projection storage.

Preserve ordering and checkpoint correctness when introducing concurrency.

### Stage 5: Advanced Infrastructure

Only when measured workloads demand it, consider:

- Dedicated event-store products.
- Partitioning.
- Sharding.
- Advanced indexing.
- More sophisticated concurrency control.
- Distributed processing.

The appropriate optimization depends on the application's actual consistency, availability, and throughput requirements.

## 9. Snapshots Solve a Different Problem

Snapshots reduce the cost of reconstructing an aggregate from a long event stream.

They do not automatically solve:

- Expensive queries across unrelated streams.
- Broad command-context consistency queries.
- Excessive false conflicts.
- Projection lag.
- Slow external delivery.
- High append contention.

Use snapshots for expensive state rehydration, projections for expensive read models, selective queries for excessive consistency-query costs, and feed optimizations for delivery backlogs.

Do not introduce snapshots as a universal event-store optimization. See [memento-pattern.md](memento-pattern.md) for snapshot design, compatibility, and Memento guidance.

## 10. Retry and Contention Policies

Conditional append failures require re-evaluation, not blind retries.

Use bounded retry policies:

1. Discard events calculated from stale state.
2. Reload the relevant facts.
3. Rebuild the command context.
4. Re-evaluate business rules.
5. Attempt a new conditional append.

Under repeated conflicts, use backoff, command queues, serialized processing for the relevant business boundary, or a retryable response.

Monitor conflict rates and exhausted retries.

A high false-conflict rate suggests the consistency query might be too broad. Repeated genuine conflicts may instead indicate a highly contended business invariant that requires coordination.

Do not weaken consistency guarantees simply to improve throughput.

## 11. Benchmarking Guidance

This reference intentionally provides no fixed reference measurements: performance depends on schema, indexes, transaction isolation, concurrency, payload size, hardware, and workload.

High-throughput or advanced configurations should benchmark against realistic data volumes, contention, and failure scenarios rather than extrapolating from tiny datasets or an unrelated deployment.

Relatively simple implementations can handle meaningful workloads. Measure the actual bottleneck before introducing complexity:

- Use production-like event counts and concurrent writers.
- Measure both throughput and tail latency, including retry/conflict behavior.
- Include projection lag and external feed delivery, not only append speed.
- Record the database, isolation level, worker counts, and hardware for any result you publish.

The authoritative event history can also serve as a durable source for projections and external feeds. Measure realistic workloads before introducing complexity.

## Final Principles

Optimize the part of the architecture that is demonstrably expensive:

- Read costs suggest projections or indexing.
- False conflicts suggest narrower consistency queries.
- Rehydration costs suggest snapshots.
- Write contention suggests better concurrency mechanisms.
- Projection lag suggests improved processing or batching.
- External delivery lag suggests feed and publication optimization.

Preserve correctness first.

Keep authoritative business facts in the event history. Treat projections and consumer state as derived data. Use independent checkpoints and reliable delivery mechanisms.

**Prefer the smallest effective optimization. Introduce additional infrastructure only when its measurable benefits justify its cost.**
