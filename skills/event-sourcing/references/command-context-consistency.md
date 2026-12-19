# Command-Context Consistency and Dynamic Consistency Boundaries

> **When to read:** Designing or reviewing command-context consistency, DCB queries, conditional append semantics, conflict handling, tags, or cross-boundary invariants. For schema and append implementation see [event-store-schema-and-append.md](event-store-schema-and-append.md).

## Read Only What You Need

| Task | Read |
|---|---|
| Decide between aggregates, CCC, and DCB | Overview, CCC and DCB, and Alternatives to CCC/DCB |
| Define a command handler and its consistency query | The Command Context, Dynamic Consistency Boundaries, Event-Type-Only Consistency Queries |
| Define query, position, and append semantics | Query Semantics, Sequence Positions and High Watermarks, Conditional Append |
| Handle conflicts and retries | Conflict Handling and Retries |
| Use projections as command contexts or evolve event types/tags | Using Projections as Command Contexts, Event-Type Evolution, When to Introduce Tags |
| Reason about invariants across boundaries or stores | Cross-Boundary Invariants |


## Overview

Command-Context Consistency (CCC) and Dynamic Consistency Boundaries (DCB) provide an alternative to aggregate-based consistency in Event Sourcing.

Instead of defining permanent consistency boundaries around aggregates, a command identifies the historical facts it needs to make a decision. It derives a temporary decision model from those facts and appends new events only if no relevant events have appeared since the model was constructed.

The fundamental operation is:

1. Read relevant events.
2. Derive the command context.
3. Evaluate business rules.
4. Attempt a conditional append.
5. If the relevant history changed, discard the decision and try again using fresh facts.

The event store must enforce the condition atomically with the append.

This approach can be implemented without aggregates, permanent stream ownership, or a centralized entity model.

## CCC and DCB

**Command-Context Consistency (CCC)** describes the architectural approach: the consistency boundary is determined by the facts required for a particular command.

**Dynamic Consistency Boundaries (DCB)** provides a specification and implementation model for querying sequenced events and conditionally appending new events.

The DCB specification supports event queries using event types and/or tags and conditional append operations that fail when matching events have appeared since a specified sequence position.

These concepts are closely related, but the terms are not interchangeable in every context. CCC describes the decision-oriented consistency approach; DCB provides a formal event-store contract and query model for implementing it.

**Status:** DCB is an emerging specification with multiple implementations and ongoing practitioner debate about its day-two costs. It is a legitimate option to evaluate, not a default replacement for aggregates.

Official specification: https://dcb.events/specification/

### Day-Two Trade-Offs to Evaluate

- **Tags are write-time decisions.** High-cardinality tags create large indexes; missing, wrong, or inconsistently assigned tags make queries incomplete and compromise correctness.
- **Query completeness evolves with the model.** Adding or redefining an event type requires reviewing every dependent command query. Treat this as a maintenance responsibility, not a one-time design step.
- **Retagging is a migration.** Changing tag values for historical events means rewriting or reindexing authoritative history through an explicit, governed migration.
- **Subscriptions, checkpoints, archival, and versioning need the same scrutiny.** Verify how filtered queries interact with ordering gaps, replays, retention, and schema evolution in the chosen store.
- **A broad dynamic query is not automatically cheaper.** It can increase read volume, false conflicts, and lock contention compared with a clear aggregate or command boundary.

## The Command Context

A command context is the information needed to make one particular business decision.

It is not necessarily a persistent aggregate or entity. It may be a temporary data structure reconstructed from a subset of the event history.

For example, consider a vehicle-rental business:

- `InfleetVehicle` needs to know whether a vehicle was received and inspected.
- `ReleaseVehicleForRental` needs to know whether the vehicle is in the fleet and available.
- `InspectVehicle` needs the information relevant to inspection eligibility.

Each command derives its own decision context.

There is no requirement for all capabilities to share one universal Vehicle aggregate containing every property, lifecycle state, and invariant.

### Command Handler Responsibilities

A command handler typically:

1. Defines or obtains the query for relevant events.
2. Reads those events and a consistent sequence position.
3. Builds the command context.
4. Executes the domain decision.
5. Attempts a conditional append.
6. Re-evaluates the command if the append fails because of a conflict.

Keep business decisions separate from event-store mechanics. A decider or domain service can receive an already constructed command context and return events without knowing how the consistency condition is persisted. The store enforces the mechanical conditional append atomically; domain code still owns the business invariants.

## Dynamic Consistency Boundaries

A consistency boundary represents the set of historical facts that must remain unchanged between the command's read and append.

With aggregate-based consistency, the boundary is usually an aggregate stream.

With CCC/DCB, the boundary can be defined dynamically by the command's event query.

This is useful when:

- Multiple capabilities operate on overlapping but distinct information.
- Business invariants do not naturally align with aggregate boundaries.
- A command needs information from multiple streams.
- A centralized aggregate would introduce unnecessary coupling.
- Consistency requirements vary between commands.

The command's query determines which concurrent changes must cause its append to fail.

## Event-Type-Only Consistency Queries

A particularly simple approach uses only event types to identify relevant facts.

The event store does not need to inspect payloads, understand domain objects, or maintain domain-specific indexes.

### Example: Warehouse Inventory

Suppose a warehouse has a `ReserveStock` command.

Its invariant is:

**Available inventory must never become negative.**

Four event types change available inventory:

- `GoodsReceived`
- `StockReserved`
- `ReservationReleased`
- `StockAdjusted`

The command queries all events of those types.

Conceptually:

```php
$query = EventQuery::eventTypes([
    GoodsReceived::class,
    StockReserved::class,
    ReservationReleased::class,
    StockAdjusted::class,
]);
```

It derives the available quantity for the requested product by processing the matching events and considering only events relevant to that product.

If sufficient stock exists, it attempts to append `StockReserved`.

The append condition requires that no event matching the query has been recorded after the sequence position associated with the original read.

If another matching event appeared, the append fails. The command reloads the history and recalculates availability.

No aggregate reconstruction, aggregate identifier, event tags, or payload indexes are required for this implementation.

### Correctness Versus False Conflicts

A query must include every event type capable of invalidating the business decision.

There are three possible query designs:

| Query | Result |
|---|---|
| Complete but broad | Correct, although it may cause unnecessary reads and retries. |
| Complete and selective | Correct, with fewer unnecessary conflicts. |
| Incomplete | Potentially incorrect; stale decisions may commit. |

Suppose two users reserve stock simultaneously:

- User A reserves five units of product X.
- User B reserves three units of product Y.

A type-only query may cause User B's append to fail when User A records `StockReserved`, even though the products are unrelated.

This is a false conflict.

It is safe because User B must reload the history and recalculate availability before retrying.

By contrast, omitting `StockAdjusted` from the query would be dangerous if a stock adjustment could invalidate the reservation decision. A concurrent adjustment could go undetected, allowing an invalid reservation.

**Overly broad queries create performance problems. Incomplete queries create correctness problems.**

When uncertain, prefer a broader complete query.

## Query Semantics

The DCB specification defines queries as one or more query items.

Each query item can contain:

- Event types.
- Tags.
- Both event types and tags.

An event matches a query item when its type matches at least one specified type and it contains all tags specified by that item.

Multiple query items are combined with OR semantics.

This permits queries that describe several different groups of relevant events.

For example, a command may need:

- `OrderPlaced` and `OrderCancelled` events tagged with a particular order ID.
- `PaymentReceived` events tagged with a particular account ID.

The overall query matches either group.

Type-only queries are simply query items with event types and no tag restrictions.

For a type-only strategy, events do not need to carry domain-specific tags. When implementing the full DCB event model, expose the tag collection even when it is empty.

See https://dcb.events/specification/ for the normative query semantics.

## Sequence Positions and High Watermarks

A conditional append must know which part of the event history the command already considered.

The event store assigns each persisted event a unique sequence position with a deterministically defined order.

When constructing a command context:

1. Obtain a high watermark representing the event-log position visible to the read.
2. Read the relevant events from that same consistent view.
3. Derive the decision model.
4. Attempt an append with the condition that no matching event exists after the captured watermark.

Conceptually:

```php
$batch = $eventStore->read($query);

$context = $contextBuilder->build($batch->events);

$newEvents = $decider->decide($command, $context);

$eventStore->append(
    events: $newEvents,
    condition: AppendCondition::failIfMatchingEventsExistAfter(
        query: $query,
        position: $batch->highWatermark,
    ),
);
```

The returned high watermark must represent a consistent read snapshot, not merely the position of the last matching event.

It may be greater than the position of the last matching event or greater than every returned event when the query matches nothing.

### Multiple or Chained Reads

If constructing a command context requires multiple dependent reads, capture the high watermark before the first read.

For example:

1. Read a student's course subscriptions.
2. Derive the set of courses.
3. Read the relevant course details.

Using the position of the second read alone is insufficient because the first read may have become stale during the process.

Use a common high watermark for all reads and validate the combined query against that position during append.

See the DCB specification's append-condition section and its discussion of chained reads.

## Conditional Append

The append condition expresses:

**Fail if any event matching this query has been recorded after this sequence position.**

If a matching event exists, reject the entire append.

Otherwise, persist all supplied events atomically.

The conditional validation and the write must form one atomic operation.

A separate check followed by an unconditional insert is not sufficient. Another writer could invalidate the context between the check and insertion.

The event store must guarantee:

- Unique sequence positions.
- A well-defined event ordering.
- Atomic persistence of an event batch.
- Atomic validation of the append condition.
- Visibility of previously committed matching events during validation.
- No competing append can bypass the consistency mechanism.

See [event-store-schema-and-append.md](event-store-schema-and-append.md) for implementation options.

## Conflict Handling and Retries

A conditional append failure means the decision context may be stale. It does not necessarily mean the business command is invalid.

On conflict:

1. Discard the newly calculated events.
2. Reload the relevant historical facts.
3. Rebuild the command context.
4. Re-evaluate every business invariant.
5. Attempt a new conditional append.

Never blindly resubmit previously computed events.

Use bounded retries. After repeated conflicts, apply backoff, queue the operation, serialize the relevant work, or return a retryable conflict to the caller.

Track:

- Conditional append failure rate.
- Retry count per command.
- Exhausted retry count.
- Number of events read per command.
- Time spent constructing command contexts.
- Time spent waiting for append serialization or locks.

High conflict rates may indicate that the boundary is broader than necessary or that commands should be coordinated differently.

## Using Projections as Command Contexts

A persistent projection can serve as a command context when reconstructing relevant state from the event history becomes expensive.

The projection must track the event-log position through which it has been processed.

A command can then:

1. Read the projected state and its checkpoint.
2. Execute its decision.
3. Append conditionally, rejecting the operation if a relevant event appeared after the projection checkpoint.

This ensures that the projection is still suitable for the command's decision when the append succeeds.

A projection without a corresponding consistency check is merely a potentially stale read model. Do not use it as the basis for an invariant-protecting command unless the write operation validates its freshness.

## Event-Type Evolution

When a new event type is introduced, review every command-context query whose invariant the event can affect.

For example, suppose `StockTransferred` is introduced and it decreases available inventory in one warehouse.

Any command whose inventory decision can be invalidated by this event must include it in its consistency query.

Failing to update the query can create a concurrency defect even when projections, replay, and historical reconstruction are correct.

Treat query completeness as part of domain correctness, not merely query optimization.

Also preserve event-type semantics. If an event begins representing a different business fact, review the queries and projections that depend on its existing meaning.

## When to Introduce Tags

Event-type-only queries are a good starting point when they are correct and performant.

Tags allow more selective queries without requiring the event store to inspect payloads.

For example:

- `StockReserved` tagged with `ProductId:123`.
- `StockAdjusted` tagged with `WarehouseId:5`.
- `PaymentReceived` tagged with `AccountId:42`.

A reservation for product 123 can then query only inventory events tagged for that product.

Introduce tags when:

- Broad queries read too many irrelevant events.
- False conflicts are materially affecting throughput.
- Event-type queries are too expensive.
- The domain has stable query dimensions that are worth indexing.

Tags are decisions made when events are written. Incorrect, missing, or inconsistently assigned tags can make queries incomplete and compromise correctness.

Do not add tags speculatively before identifying a real need.

## Cross-Boundary Invariants

Command-context consistency works only when the event history relevant to a business decision can be read and validated under the same consistency mechanism.

Some business invariants span multiple streams, capabilities, or bounded contexts. Do not assume that independently consistent event streams automatically provide consistency across those boundaries.

When an invariant spans multiple sources, explicitly determine how it is protected.

Possible approaches include:

- **Wider command context:** Include all relevant events in one consistency query when they reside in the same event store and can be validated by one atomic conditional append.
- **Shared transaction:** Use database constraints, locking, or a transaction spanning the required records when the relevant data is managed within one transactional database.
- **Authoritative invariant ownership:** Assign responsibility for enforcing the invariant to the capability that owns the relevant business decision. Other capabilities request decisions or reservations from that owner rather than independently enforcing the same rule.
- **Coordination process:** Use a process manager or other coordination mechanism when multiple capabilities must participate in a business operation.
- **Saga and compensating actions:** When an invariant cannot be enforced atomically across independent transactional boundaries, model the operation as an explicit workflow with intermediate states, failure handling, and compensating actions where appropriate.

### Multiple Event Stores

A command that reads from multiple independently managed event stores cannot assume that separate high watermarks provide one atomic read snapshot or that a conditional append in one store protects facts read from another.

Without a shared transactional boundary, distributed coordination, or another explicit consistency mechanism, concurrent changes in another store may invalidate the command's decision without being detected by the local append.

Do not claim strong cross-store consistency when the implementation cannot enforce it.

### Important Rules

- Do not split a business invariant across independently updated projections and assume it remains strongly consistent.
- Do not treat read models as authoritative merely because they contain data from multiple capabilities.
- Do not rely on compensating actions to protect an invariant that must never be violated, such as preventing a financial account from authorizing more spending than permitted.
- When immediate global consistency is required, establish an appropriate authoritative boundary or coordination mechanism.
- When eventual consistency is acceptable, make intermediate states and failure handling explicit in the business process.

The goal is not to force every capability into one aggregate or transaction. It is to ensure that every business invariant has a deliberate and enforceable consistency strategy.

## Alternatives to CCC/DCB

CCC/DCB is one consistency approach, not a requirement for event-sourced systems. Simpler or alternative mechanisms often fit better:

- **Aggregate streams** when invariants naturally align with a cohesive aggregate boundary.
- **Event-type-only queries** when broad queries are correct and conflict rates are acceptable; this is a simple starting form of command-context consistency.
- **Shared local database transaction** when a few records must change atomically in one database and a durable async process is unnecessary.
- **Multi-stream transactional append** when the event store supports atomic appends across selected streams and its conflict/locking semantics are verified; avoid assuming that support from a generic append API.
- **Process stream or process manager** when coordination spans independent consistency boundaries and intermediate states are acceptable.

Choose per capability and keep the mechanism explicit. Do not add DCB queries or tags merely to avoid modeling an aggregate that already fits.

## Relationship to Aggregates

CCC/DCB does not make aggregates obsolete.

Aggregates remain useful where business invariants naturally align with a cohesive object boundary.

Command-context consistency is useful where consistency requirements vary by command and permanent aggregate boundaries would introduce unnecessary coupling.

These approaches can coexist in a system. Select the appropriate consistency model for each domain or capability.

Do not use command-context consistency merely to avoid writing aggregates, and do not impose aggregates when they do not naturally represent the business invariants.
