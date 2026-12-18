# Event Store Optimization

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
- Insufficient storage or operational capacity.

Do not use a solution for one bottleneck to address an unrelated problem.

## 1. Start With Event-Type-Only Queries

When using command-context consistency, begin with the event types capable of invalidating each command's decision.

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

Instead of reconstructing the entire history on each query, the application reads the appropriate projection.

### Projection Requirements

- Projections are derived from authoritative events.
- Projection updates are deterministic.
- Projection processing is idempotent.
- Projections are rebuildable.
- Checkpoints are durable.
- External side effects do not occur during projection rebuilding.

### Projections Used for Commands

A projection can also provide the command context for an invariant-protecting command.

However, it must retain the event-log position through which it has been processed.

The command's append condition must reject the operation if relevant events have appeared after that checkpoint.

Without this check, a projection is simply a potentially stale view and cannot safely protect an invariant.

See `command-context-consistency.md`.

## 3. Reduce False Conflicts With More Selective Queries

When complete event-type-only queries generate excessive false conflicts, make the queries more selective.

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

## 4. Diagnose the Actual Bottleneck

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

Do not assume a single optimization solves every problem.

## 5. Progressive Optimization Stages

### Stage 1: Minimal Event-Type Queries

Start with:

- Append-only event records.
- Event types.
- A reliable sequence position.
- Event-type queries.
- Atomic conditional appends.
- Bounded conflict retries.

No aggregates, tags, payload indexes, or specialized event-store products are required for this approach.

### Stage 2: Persistent Projections

Introduce projections when reads become expensive.

Maintain query-friendly state derived from events and use durable checkpoints.

For command contexts, ensure the conditional append validates that no relevant events appeared after the projection's checkpoint.

### Stage 3: Selective Queries

Introduce tags or indexed event attributes when false conflicts or query costs become significant.

Preserve query completeness.

### Stage 4: Advanced Infrastructure

Only when measured workloads demand it, consider:

- Dedicated event-store products.
- Partitioning.
- Sharding.
- Advanced indexing.
- Batched reads and writes.
- Dedicated subscription infrastructure.
- More sophisticated concurrency control.
- Distributed processing.

The appropriate optimization depends on the application's actual consistency, availability, and throughput requirements.

## 6. Snapshots Solve a Different Problem

Snapshots reduce the cost of reconstructing an aggregate from a long event stream.

They do not automatically solve:

- Expensive queries across unrelated streams.
- Broad command-context consistency queries.
- Excessive false conflicts.
- Projection lag.
- High append contention.

Use snapshots for expensive state rehydration, projections for expensive read models, and selective queries for excessive consistency-query costs.

Do not introduce snapshots as a universal event-store optimization.

## 7. Retry and Contention Policies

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

## 8. Benchmarking and Reference Measurements

Relatively simple implementations can handle meaningful workloads.

Measure realistic workloads before introducing complexity.

## Final Principle

Optimize the part of the architecture that is demonstrably expensive.

- Read costs suggest projections or indexing.
- False conflicts suggest narrower consistency queries.
- Rehydration costs suggest snapshots.
- Write contention suggests better concurrency mechanisms.
- Operational constraints may justify a different storage backend.

**Preserve correctness first. Prefer the smallest effective optimization. Introduce additional infrastructure only when its measurable benefits justify its cost.**
