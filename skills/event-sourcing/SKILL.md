---
name: event-sourcing
description: Use this skill when evaluating, designing, or implementing Event Sourcing in a PHP application. Triggers on questions about event stores, event streams, aggregates, command contexts, projections, snapshots, event replay, temporal queries, consistency boundaries, Command-Context Consistency (CCC), Dynamic Consistency Boundaries (DCB), dual-write problems, transactional outboxes, durable event feeds, CQRS with event sourcing, or PHP event-sourcing libraries (Ecotone, Prooph, EventSauce, Patchlevel). Explains Event Sourcing as an authoritative, immutable history of business facts; distinguishes event-oriented domain modeling from event-sourced persistence; evaluates when Event Sourcing provides sufficient architectural value versus conventional persistence; and covers aggregate-based and command-context approaches, minimal implementations, reliable event publication, and progressive optimization.
---

# Event Sourcing for PHP Applications

## Core Definition

Event Sourcing is a state-management and persistence pattern in which the authoritative source of truth is an append-only history of immutable events representing facts that have occurred in the system.

Instead of persisting only the latest state of an entity, the system records the events that produced that state. Current state is derived by processing the relevant events in order.

Two defining characteristics:

1. **The event history is authoritative.** Current state, projections, and snapshots are derived representations, not independent sources of truth.
2. **The event history informs future decisions.** Commands use relevant historical facts to determine whether new events may be recorded. The history is not merely an audit trail alongside an otherwise authoritative mutable model.

A system that writes audit records or publishes domain events while relying on mutable database records as its actual source of truth is not necessarily event-sourced.

A specialized product is not required. An append-only table in PostgreSQL, MySQL/MariaDB, or another relational database can implement Event Sourcing, provided it correctly supports the necessary persistence, retrieval, ordering, and concurrency guarantees.

**Do not assume Event Sourcing requires complex infrastructure.** A small append-only event log with conditional appends can be a legitimate starting implementation. Aggregates, tags, projections, snapshots, and specialized infrastructure are introduced when the domain or measured workload warrants them.

## Event Sourcing Is Not

Related concepts, but separate architectural decisions:

- **Event-driven development:** Modeling business behavior around meaningful events is useful independently of how state is persisted.
- **Domain events:** Represent facts about business activity. They can be published on a bus or used without Event Sourcing. Event-store records are not automatically integration messages.
- **CQRS:** Optional. Event Sourcing naturally enables CQRS because the event history is the write-side source of truth and projections can serve as read models, but separate read and write models are not mandatory.
- **Eventual consistency:** Projections may update synchronously or asynchronously. Event Sourcing does not inherently require eventual consistency.
- **Microservices:** An event-sourced application can be a conventional monolith using a single relational database.
- **Aggregates:** Aggregate-based event streams are one implementation approach, not a prerequisite.
- **Message brokers:** An event store is not necessarily a message broker. Persisting authoritative business facts and delivering integration messages are separate concerns. A broker alone is not an event store: it cannot reconstruct authoritative state or enforce conditional appends against history unless it provides equivalent guarantees.
- **Transactional outboxes:** An outbox is a reliable messaging pattern for coordinating conventional persistence with message publication. Event Sourcing can eliminate the need for a separate outbox entry when the event history itself is the authoritative record of the business change.

Event Sourcing determines how authoritative application state is persisted. It does not dictate deployment architecture, messaging infrastructure, or the object model.

## Architectural Stance

**Model business behavior explicitly. Choose event-sourced persistence when preserving business facts as the authoritative record provides sufficient value. Prefer event-oriented domain modeling when it clarifies decisions and facts, but do not assume every domain needs it or that it implies event-sourced persistence.**

Do not begin domain design by assuming database tables and CRUD operations accurately represent the business. Understand the decisions, processes, events, and information needs first.

Meaningful domain events, decision-oriented commands, and independently defined read models are valuable even when conventional relational persistence is ultimately selected.

Event Sourcing preserves this understanding over time by making immutable business facts the foundation from which capabilities derive their own state.

However, this does not mean every application needs Event Sourcing. Evaluate the domain, its expected evolution, the value of retaining historical facts, and the long-term responsibilities of the implementation.

**Start with the simplest correct implementation.** Do not introduce aggregates, tags, projections, snapshots, or sophisticated infrastructure merely because the application is event-sourced.

## When to Use Event Sourcing (and When NOT To)

Evaluate Event Sourcing as a first-class architectural option. Do not restrict its consideration to explicit audit or historical-query requirements.

| Motivation | Why Event Sourcing Helps |
|---|---|
| Complete audit history | Every accepted state change is recorded as an immutable fact. |
| Temporal queries | Historical state can be reconstructed at any point in the recorded timeline. |
| Business process evolution | New process steps and capabilities can consume existing facts without rewriting historical records. |
| Independent domain capabilities | Different capabilities derive their own decision-specific state from shared immutable facts without depending on one centralized mutable entity model. |
| Explainability and debugging | The system can explain how it reached its current state from the decisions and events that produced it. |
| Replay and recovery | Projections can be rebuilt and alternative read models created from historical facts. |
| Complex business lifecycles | Multi-step processes, corrections, reversals, and state transitions are represented explicitly. |
| Multiple projections | Different read models derive from the same history without making any one authoritative. |
| Preservation of business intent | Events record what actually happened, rather than merely the differences between two database records. |
| Independent capability evolution | New capabilities can interpret existing facts for their own decisions without requiring every existing capability to understand a centralized mutable entity model. |
| Elimination of state/event dual writes | The authoritative business change is recorded once. Current-state representations and event feeds derive from that record instead of being independently written as competing representations. |

### Domain Evolution and Capability Independence

This motivation goes beyond traditional audit and temporal-query arguments.

Consider a vehicle-rental business that initially runs:

`Acquire → Receive → Infleet → Release`

Later, the business introduces mandatory inspection:

`Acquire → Receive → Inspect → Infleet → Release`

With an entity-centric design, this change can require modifications to shared entity structures and centralized lifecycle logic.

With an event-oriented, event-sourced design, the new capability records a `VehicleInspected` fact. The infleet capability incorporates that fact into its own decision context. Receiving and inspection need not share a universal Vehicle object containing every property and transition.

Each capability derives the state it needs from the historical facts relevant to its decisions.

This is especially valuable when a business expects to acquire new processes and capabilities over time.

However, the benefit is not exclusive to Event Sourcing. Well-designed event-oriented systems with conventional persistence can also support independent capabilities. Event Sourcing makes immutable facts the shared foundation but does not automatically guarantee independence or eliminate coupling.

Historical compatibility matters when introducing new capabilities. Existing records may predate a new event type. Determine whether historical baseline events, explicit initialization, migration, or a transition policy is needed.

### When Conventional Persistence Is More Appropriate

| Situation | Why Conventional Persistence May Be Better |
|---|---|
| Simple administrative CRUD | The application primarily needs latest values, with little meaningful historical behavior. |
| Static or reference data | Preserving every modification as an immutable business fact offers little value. |
| Simple preferences and configuration | Current state is normally sufficient. |
| Simple audit requirements | A conventional audit table or change log satisfies the requirement with less complexity. |
| No meaningful replay or temporal needs | There is no compelling reason to retain and interpret the complete state-transition history. |
| Operationally constrained teams | The team cannot reasonably maintain event versioning, replay, consistency, and event-store responsibilities. |

### Reasons That Are NOT Sufficient by Themselves

Do not adopt Event Sourcing merely because:

- The application uses domain events.
- The application publishes messages to a broker.
- The application needs CQRS.
- The application uses DDD or aggregates.
- It may eventually need an audit trail.
- It needs to scale.
- Event Sourcing is perceived as more modern or architecturally sophisticated.
- It has complex business logic that does not benefit from preserved history.
- The team wants to future-proof without identifying concrete benefits.

## Decision Workflow

When evaluating whether to event-source a domain, bounded context, or application:

1. **Understand business behavior.** Identify meaningful decisions, facts, processes, and state-transition rules. Do not assume the database schema is the domain model.
2. **Evaluate historical value.** Would preserving every accepted fact provide meaningful auditability, temporal queries, explainability, or replay?
3. **Evaluate domain evolution.** Is the business likely to introduce capabilities or process steps that would consume historical facts independently of existing ones?
4. **Evaluate modeling independence.** Would capabilities benefit from deriving their own decision-specific state rather than sharing a centralized mutable entity model?
5. **Evaluate projection value.** Are there multiple meaningful read models or future consumers that would benefit from rebuilding or reinterpreting the history?
6. **Evaluate dual-write problems.** Does the application need to persist a mutable business record and separately publish an event describing the same change? Could the business fact itself become the authoritative persisted record?
7. **Evaluate long-term responsibilities.** Can the team support event schema evolution, consistency guarantees, replay, projections, privacy requirements, reliable publication, and monitoring?
8. **Compare alternatives.** Could conventional persistence with domain events, audit tables, an outbox, or explicitly modeled workflows deliver the same benefits at substantially lower cost?
9. **Choose the appropriate scope.** Event-source the application, bounded context, process, or aggregate only where benefits justify costs.

If none of the motivations provides meaningful value, use conventional persistence. Do not assume an entire application needs one persistence strategy — selective Event Sourcing is valid, provided ownership, integration, and consistency boundaries are explicit.

### Pilot Before Full Adoption
Prefer a small, low-consequence feature or bounded context with a finite lifecycle for a first implementation. Define an exit or rollback path, and avoid learning the core domain, a new modeling style, and new tooling all at once. Expand only when the pilot shows concrete value and the team can operate versioning, replay, consistency, and monitoring. Treat this as practical risk reduction, not a mandatory gate.

## Core Concepts

- **Event:** An immutable fact describing something that happened in the past and caused a state transition. Past-tense naming (`OrderPlaced`, `PaymentReceived`, `VehicleInspected`). An event is not a command, intention, or instruction.
- **Event history / stream:** An ordered sequence of events from which relevant state can be derived. Streams may partition by aggregate, process, entity, or another logical key. Some implementations instead use a single globally sequenced event log.
- **Event store:** Infrastructure that persists and retrieves the authoritative history. Its required capabilities depend on the consistency model.
- **Global sequence position:** A unique position identifying an event in a well-defined order. Useful for event replay, projections, checkpoints, and query-oriented consistency.
- **Aggregate:** An optional DDD consistency boundary grouping related entities and value objects under a root. Event Sourcing does not require aggregates.
- **Command context:** The information required to make a particular business decision, derived from relevant historical facts.
- **Command-Context Consistency (CCC):** A consistency approach in which a command's decision context is derived from relevant historical facts, and its append is accepted only if those facts have not changed since they were read.
- **Dynamic Consistency Boundaries (DCB):** A specification and approach for expressing read queries and conditional appends without requiring permanent aggregate-based consistency boundaries.
- **Projection:** A derived read model built by processing events. Never the authoritative source of truth.
- **Snapshot:** A cached representation of derived state at a particular event position. An optional optimization.
- **Reactor / process manager:** Responds to committed events by initiating further actions or coordinating processes. Separate from deterministic event application.
- **Event feed:** A durable reader of the authoritative event history that publishes or delivers selected events to other capabilities or systems. Each consumer maintains its own progress position.

## Architectural Approaches

### 1. Aggregate-Based Event Sourcing

The traditional DDD approach:

1. A command identifies the aggregate to modify.
2. The aggregate's event stream is loaded and its state rebuilt by replaying events.
3. The aggregate evaluates the command and protects its invariants.
4. New events are appended only if the expected stream version still matches.

On a conflict, reload the stream and re-evaluate the command. Never blindly retry using a stale decision.

Use this when business invariants naturally align with cohesive aggregate boundaries.

Do not automatically group everything sharing a noun into one aggregate.

### 2. Command-Context Event Sourcing

Define consistency boundaries around the historical facts each command needs:

1. Identify the relevant historical facts.
2. Derive a temporary state representation.
3. Apply business rules and produce new events.
4. Append only if the relevant history has not changed since it was read.

No permanent, centralized aggregate object is required. Different capabilities can derive different representations from the same event history.

This is especially useful when capabilities have overlapping but distinct information and consistency requirements.

**Status:** CCC is an approach; DCB is an emerging specification with multiple implementations and active debate about day-two trade-offs. Evaluate it against your consistency, query, retention, and operational needs rather than treating it as a default replacement for aggregates. See `references/command-context-consistency.md` for maturity caveats, alternatives, and trade-offs.

The event store must enforce conditional appends atomically. A simple expected-stream-version check does not automatically provide command-context consistency.

### 3. Event-Type-Only Consistency Queries

A simple starting implementation uses only the event types that can affect a command's decision.

For example, a stock reservation command may query:

- `GoodsReceived`
- `StockReserved`
- `ReservationReleased`
- `StockAdjusted`

It derives inventory state for the requested product and appends `StockReserved` only if no event of those types has appeared since the query was evaluated.

This can work without aggregates, tags, payload indexes, or a specialized event store.

**Consistency queries must be complete.** A broad query causes false conflicts and retries but remains safe. An incomplete query can allow stale decisions to commit and violate invariants.

See `references/command-context-consistency.md` for the complete approach, including DCB semantics, global positions, event-type queries, retries, and projection-based command contexts.

### 4. Selective / Hybrid Event Sourcing

Event-source some domains and use conventional persistence for others.

For example:

- Event-sourced payment records.
- Conventional relational product catalog.
- CRUD user preferences.
- Outbox-based integration between contexts.

Make the authoritative persistence mechanism explicit for each piece of state. Avoid dual-write architectures in which mutable records and event streams independently claim authority.

## The Dual-Write Problem and the Authoritative Event History

One of the important architectural benefits of Event Sourcing is that it can eliminate the need to independently persist current state and the business event describing the same change.

### The Conventional Dual-Write Problem

Consider an order-processing application:

1. A customer places an order.
2. The application inserts an order record.
3. The application publishes `OrderCreated` to a message broker.

These are two independent writes to different systems. A failure between them can leave the order persisted without notifying downstream consumers.

There is also a sequencing problem. Concurrent requests may reach the database and message broker in different orders, leaving downstream systems with a history that does not correspond to the committed order of changes.

The Transactional Outbox Pattern addresses the first problem by writing both the business record and an outbox entry in the same database transaction. A relay subsequently publishes the outbox message.

This provides reliable recording of the intent to publish, but the application still maintains two representations of the same business change:

- The authoritative current-state record.
- A separate record describing what happened.

The database transaction ensures both rows are written together. It does not inherently ensure that every business operation creates a semantically correct event, or that the event and state cannot drift because of incorrect application logic.

The outbox is a valid reliability pattern, but it does not change which representation is authoritative.

### Model Business Events as the Authoritative Records

An event-sourced application reverses the relationship.

Instead of treating the Order row as authoritative and separately recording that an order was placed, persist the business fact itself:

`OrderPlaced`

Current order status, shipment views, inventory representations, and other application state are derived from the event history.

The write path has one authoritative persistence operation: append the event.

If the append fails, the business fact was not committed. If it succeeds, the fact is recorded and can be reconstructed by every interested capability.

The application no longer needs a separate mutable order record and domain-event write to represent the same business transition.

### Business Language Matters

Consider these names:

| CRUD-Oriented | Business-Oriented |
|---|---|
| `OrderCreated` | `OrderPlaced` |
| `OrderStatusUpdated` | `OrderPaid` |
| `OrderStatusUpdated` | `OrderShipped` |
| `InventoryRecordUpdated` | `StockReserved` |
| `CustomerRecordUpdated` | `CustomerRelocated` |

The first column describes database operations or record changes. The second describes meaningful business facts.

This is not an absolute naming rule. `OrderCreated` can be correct when creation itself is a meaningful business event. The important principle is to model what happened in the business rather than automatically translating CRUD operations into events.

### What Event Sourcing Does and Does Not Eliminate

| Problem | Event Sourcing's Effect |
|---|---|
| Independently writing current state and its corresponding domain event | Eliminates the need when the event is the authoritative record. |
| Current-state tables drifting from event history | Avoided as a competing-source-of-truth problem when current-state tables are derived projections. |
| Missing business events because a separate publish call was forgotten | Avoided for facts recorded directly in the authoritative event history. |
| Publishing to an external broker | Still requires reliable delivery infrastructure. |
| Duplicate message delivery | Still possible; consumers must be idempotent. |
| Independent databases disagreeing | Not automatically solved. Their derived data and delivery mechanisms still require correctness guarantees. |
| Projection failures and lag | Managed through durable processing, checkpoints, and replay. |

**Event Sourcing eliminates the local state/event dual write. It does not eliminate every dual write or distributed-delivery problem.**

See `references/event-store-implementation.md` for durable event feeds and delivery guarantees.

## Event History as a Durable Feed

The authoritative event history can serve two roles:

1. Reconstructing application state.
2. Providing a durable feed of facts to internal capabilities and external consumers.

Each consumer reads the events it needs and maintains its own position in the event history.

Examples include:

- Order-status projections.
- Inventory capabilities.
- Reporting systems.
- Search indexes.
- External integration feeds.
- Audit and compliance consumers.

A new consumer can potentially replay historical events from the beginning, rather than receiving only events published after its deployment.

This is an important difference from transient message queues and outboxes whose records may be deleted after delivery.

### Independent Consumer Checkpoints

Each consumer maintains its own checkpoint.

One consumer advancing its position must not affect another consumer's position.

A projection consumer can use its checkpoint to resume after a failure. An external feed can use its own checkpoint to resume publishing to a broker.

For external publication, record progress only after successful publication. If the process fails between broker publication and checkpoint persistence, the event may be published again. This is at-least-once delivery.

Use stable event identifiers and idempotent consumers.

For projections, update projected state and its checkpoint in the same database transaction whenever possible. This prevents a crash from advancing the checkpoint without applying the corresponding event, or applying an event without recording processing progress.

### Ordering

A well-defined event sequence provides a consistent order for consumers to follow.

However:

- A global sequence establishes a serialization order, not necessarily a causal relationship between independent events.
- Per-stream or per-aggregate ordering may be sufficient for many business requirements.
- External brokers may require partition keys or sequential publication to preserve the relevant ordering guarantees.
- Parallel consumers can reorder processing unless the partitioning and sequencing strategy prevents it.

Do not assume that a globally ordered event store automatically guarantees globally ordered external message processing.

## Modeling Events

1. **Model decisions, not database operations.** An event expresses a meaningful business fact, not a row update. If you cannot describe an event without saying "and," it might be two events.
2. **Capture sufficient information.** Preserve the facts needed to reconstruct state and make future decisions without mutable external dependencies.
3. **Preserve business intent.** Prefer `OrderCancelled` over `OrderUpdated` when cancellation is the meaningful decision.
4. **Avoid property-update fragmentation.** One event per field can split a single business decision into meaningless pieces.
5. **Avoid indiscriminate whole-record events.** A generic event carrying the entire record on every update discards intent and forces subscribers to diff state.
6. **Match granularity to actual decisions.** Coarse events are appropriate when a single action genuinely produces the whole record. Fine-grained events are appropriate for distinct partial decisions.
7. **Listen to consumers.** If multiple event types always receive identical handling and have no independent business meaning, reconsider whether they should be separate.
8. **Use ubiquitous language and past tense.** Avoid generic names such as `CustomerUpdated`.

If one business decision changes several fields, one event may be appropriate. Do not split an operation merely to produce more granular events.

### Event Granularity Examples

| Poor Modeling | Better Modeling |
|---|---|
| `CustomerUpdated` on every update | `CustomerEmailChanged`, `CustomerRelocated`, or `CustomerProfileEdited` |
| `OrderRowUpdated` | `OrderItemAdded`, `OrderConfirmed`, or `OrderCancelled` |
| One event per field regardless of intent | One event per meaningful business decision |
| One enormous event containing every field | Events containing the information relevant to the actual decision |

Names should express business facts rather than database operations. For example, prefer `OrderPlaced` when placing an order is the meaningful business event; `OrderCreated` is appropriate only when creation itself is the relevant domain fact.

## Projections and External Interactions

Projections derive query-friendly state from events. They must be rebuildable and deterministic.

- Projection transformations must not perform external I/O.
- Projection persistence belongs in infrastructure.
- Asynchronous consumers must handle duplicate delivery.
- Rebuilding a projection must not repeat external side effects.
- Synchronous and asynchronous projection updates are separate product decisions.
- A projection used for command decisions must retain its event position and participate in conditional append validation.
- Projection updates and their processing checkpoints should be committed atomically when they share a transactional database.

External data needed for a decision must be captured in the event at decision time. Never let replay depend on mutable external APIs or current infrastructure state.

Emails, webhooks, payments, and other external effects belong in reactors or process managers. Use reliable publication mechanisms and make consumers idempotent.

### Choosing Between an Event Feed and an Outbox

When the authoritative source is an event store, use its durable event history as the source for projections and integration feeds where appropriate.

Do not write a second outbox entry for the same authoritative business fact merely because another capability needs to hear about it.

However, the Transactional Outbox Pattern remains appropriate when:

- Conventional mutable persistence is authoritative.
- A business operation must atomically update a record and enqueue a corresponding integration message.
- An outbound integration message represents a separately governed delivery contract.
- An external message must be durably created as part of a transaction that also updates conventional application data.

The event store and outbox are not mutually exclusive. An event-sourced application may still use an outbox for specific integration requirements.

Do not publish every internal domain event externally without considering information exposure, contract stability, schema evolution, and consumer requirements. Introduce an integration translation layer when internal events and external messages have different meanings or contracts.

### Running Projections and Feeds in PHP

Long-running PHP workers need explicit lifecycle handling:

- Process bounded batches and clear or reset ORM state between batches; avoid one transaction for the whole run.
- Reconnect or release stale database connections deliberately, respect memory limits, and handle shutdown signals so the current batch finishes or rolls back cleanly.
- Advance checkpoints only after successful processing/publication, and make restarts idempotent.
- Replay and catch-up must not repeat external side effects. Monitor lag, failures, and checkpoint position.
- Verify the exact worker, queue, and ORM behavior of your framework/version before relying on it. See `references/event-store-implementation.md` and the `reliable-messaging` skill.

## Correcting Mistakes and Evolving Schemas

Recorded facts are immutable.

- **Projection wrong:** Correct the projection and rebuild from events.
- **Business outcome wrong:** Append a correcting or compensating event.
- **Schema outdated:** Use explicit schema versions and pure upcasters.
- **Business semantics changed:** Prefer a new event type rather than silently changing the meaning of historical events.
- **Personal data must be erased:** Minimize sensitive data at design time and evaluate encryption, cryptographic erasure, anonymization, or governed retention against actual obligations.
- **Corrections must be found and applied safely:** Record reason/actor and stable identifiers; treat bulk corrections as idempotent operations that respect later corrections and preserve provenance. See `references/corrections-and-schema-evolution.md`.
- **History unusable:** As a last resort, perform an explicit, audited migration preserving provenance and requiring approval.

When introducing a new event type, review every command-context consistency query whose invariants the event can affect. Also review projections and external feeds that depend on the event history.

## Stream Lifetime and Closing the Books

A stream is a consistency or read boundary, not necessarily an eternal record. Choose its lifetime deliberately:

- Use a long-lived stream when the entity or process genuinely continues indefinitely.
- Use per-period or per-business-process streams when a period closes and must not silently absorb late changes; record an explicit `PeriodClosed` or equivalent business event where that rule matters.
- Do not replace one absolute ("keep streams short" or "keep everything forever") with another. Stream lifetime depends on the business process, query boundaries, retention obligations, and cost.

Summary events are business facts about a closed period; snapshots are derived optimizations and never replace authoritative history. Archiving, retention, or period closure must preserve provenance, ordering/checkpoints, rebuild and audit access, and correction history. See `references/event-store-implementation.md` and `references/event-store-optimization.md`.

## PHP Implementation Guidance

### Object Aggregate

A class records events internally (`recordThat()`), exposes them for persistence, and rebuilds its state through `apply()` or `whenXxx()` handlers.

It protects invariants in command/action methods and never publishes events directly.

### Decider

Three pure functions:

- `initialState()` creates initial state.
- `decide(command, state)` evaluates a decision and returns new events.
- `evolve(state, event)` folds an event into state without making decisions.

The handler loads relevant historical events, folds them, invokes `decide()`, and appends the result using the appropriate concurrency mechanism.

For aggregate-based implementations, this may be an expected stream version. For command-context implementations, it may be a conditional append based on the relevant query and sequence position.

See `references/decider-pattern.md`.

### Choosing an Event Store

A specialized event store is not mandatory.

For aggregate-based implementations, a relational event table with stream IDs and versions may be sufficient.

For command-context implementations, a globally sequenced append-only event log with query-based conditional append semantics may be sufficient.

Do not automatically add stream IDs, tags, payload indexes, or aggregate repositories when the domain does not require them.

The append condition must be protected atomically. Never implement it as a separate check followed by an unconditional insert.

See `references/event-store-implementation.md`.

### Reliable Event Publication

The event history can serve as the durable source for integration feeds. Each feed maintains its own checkpoint and publishes relevant events to external consumers.

Assume at-least-once delivery unless stronger end-to-end guarantees have been explicitly established.

Consumers must be idempotent, and event ordering requirements must be explicit.

See `references/event-store-implementation.md`.

### Progressive Optimization

Start with event-type queries when they are sufficient. Introduce projections for expensive reads, narrower queries and tags for excessive false conflicts, and more sophisticated infrastructure only when measurements justify it.

See `references/event-store-optimization.md`.

## Reference Usage

Read the appropriate reference before implementing or substantially changing the relevant part of an event-sourced system:

| Task | Reference |
|---|---|
| Designing command-context consistency, DCB queries, or event-type-only consistency | `references/command-context-consistency.md` |
| Implementing or changing event-store persistence, sequencing, conditional appends, or durable event feeds | `references/event-store-implementation.md` |
| Diagnosing performance, contention, false conflicts, projection costs, or scaling an event store | `references/event-store-optimization.md` |
| Designing stream lifetimes, period closure, retention, or projection/feed worker operations | `references/event-store-implementation.md`, `references/event-store-optimization.md` |
| Implementing a functional decider | `references/decider-pattern.md` |
| Testing event-sourced domains | `references/testing-event-sourced-aggregates.md` |
| Correcting historical data or evolving event schemas | `references/corrections-and-schema-evolution.md` |
| Comparing PHP Event Sourcing libraries | `references/php-libraries.md` |

Do not rely on this main skill alone when implementing concurrency-sensitive event-store infrastructure or reliable external publication. Read the relevant implementation reference and verify the guarantees of the actual database and messaging infrastructure.

## Boundaries and Rules

### Always Do

- Always treat the event history as the authoritative source of truth.
- Always represent events as immutable facts with past-tense names.
- Always make future decisions from relevant authoritative history.
- Always capture external data needed to reproduce historical decisions.
- Always enforce concurrency guarantees when appending events.
- Always ensure command-context queries include every fact capable of invalidating a decision.
- Always make conditional append validation and persistence atomic.
- Always discard stale decisions and re-evaluate commands after conflicts.
- Always make projections rebuildable.
- Always keep event application deterministic and free of external I/O.
- Always make projection updates and checkpoints atomic when they share a transactional database.
- Always distinguish internal authoritative event persistence from external message delivery.
- Always make external consumers idempotent.
- Always use independent durable checkpoints for independent consumers.
- Always govern event schemas and review affected projections and consistency queries when event types change.
- Always make authoritative persistence boundaries explicit in hybrid systems.
- Always make stream lifetime and period closure explicit when temporal boundaries matter.
- Always optimize based on measured performance and observed contention.

### Ask First

- Ask before introducing Event Sourcing into simple CRUD applications without an identified architectural benefit.
- Ask before replacing conventional persistence across an entire application when only one domain benefits.
- Ask before imposing aggregate-based consistency when invariants do not align with aggregate boundaries.
- Ask before introducing command-context consistency without atomic conditional append support.
- Ask before narrowing a consistency query if doing so could omit relevant events.
- Ask before adding tags, payload indexes, or partitioning without performance evidence.
- Ask before introducing asynchronous projections when immediate read-your-writes behavior is required.
- Ask before coupling the architecture to a specific framework, broker, or event bus.
- Ask before storing large or sensitive event payloads.
- Ask before adding snapshots without evidence that reconstruction costs justify them.
- Ask before making external event feeds replay historical events that could repeat business effects.
- Ask before exposing internal domain events as public integration contracts.
- Ask before making a breaking event schema change or migrating authoritative history.
- Ask before irreversibly closing a business period or archiving/deleting history; define provenance, rebuild, and correction impact first.
- Ask before adopting DCB/CCC beyond a prototype without checking library maturity and day-two operational costs.

### Never Do

- Never treat a projection or snapshot as the authoritative source of truth.
- Never confuse an audit log or outbox with Event Sourcing.
- Never assume Event Sourcing requires CQRS, eventual consistency, microservices, a broker, or aggregates.
- Never append events without protecting the command's consistency requirements.
- Never allow a command to commit based on stale context.
- Never omit relevant event types or facts from command-context consistency queries.
- Never confuse false conflicts with correctness failures.
- Never blindly retry previously computed events after a conditional append fails.
- Never implement conditional append as an unprotected check followed by an insert.
- Never maintain independently authoritative current-state records and event streams for the same facts.
- Never assume Event Sourcing eliminates external message-delivery concerns.
- Never advance an external feed checkpoint before its corresponding message has been durably accepted by the broker.
- Never advance a projection checkpoint without applying the corresponding projection changes.
- Never assume a global event order automatically guarantees causal or external processing order.
- Never edit or delete recorded events as an ordinary correction mechanism.
- Never make replay depend on mutable external data.
- Never allow external side effects during event application, replay, or projection rebuilding.
- Never silently duplicate business effects through repeated delivery.
- Never introduce distributed infrastructure solely because an application is event-sourced.
- Never assume cryptographic erasure automatically satisfies privacy obligations.
- Never assume a message broker is an authoritative event store.
- Never treat authoritative history as disposable merely because it was published or archived.
- Never put business invariants in projections or event-store infrastructure. The store enforces mechanical conditional appends; domain code owns business invariants.

## Relationship to Other Skills

| Skill | Relationship |
|---|---|
| `domain-events` | Domain events are individual facts. Event Sourcing persists an authoritative history of facts. |
| `php-domain-modeling` | Event-sourced domains can use aggregates, but invariants must always be protected by an appropriate consistency boundary. |
| `persistence-patterns` | The event store is an infrastructure adapter. |
| `application-layer` | Command handlers coordinate historical reads, decisions, and persistence. |
| `reliable-messaging` | Covers delivery guarantees, retries, idempotency, and duplicate handling. |

## Related Patterns

- **CQRS:** Separates command and query responsibilities; optional with Event Sourcing.
- **Outbox Pattern:** Reliably publishes messages derived from conventional database transactions or other separately governed integration operations.
- **Change Data Capture:** Reads committed database changes from a transaction log. Useful for integration and replication, but database row changes are not automatically meaningful business events.
- **Saga / Process Manager:** Coordinates multi-step workflows across transactional boundaries.
- **Compensating Transactions:** Correct business outcomes without rewriting history.
- **Functional Core / Imperative Shell:** Keeps domain decisions deterministic and separate from infrastructure.
- **Event Modeling:** Identifies events, commands, views, and process flows independently of persistence.
- **Memento:** Snapshots capture state for faster reconstruction; Event Sourcing retains authoritative history.

The central architectural principle:

**Understand what happens in the business, preserve meaningful facts when doing so provides lasting value, and choose the simplest consistency and persistence mechanisms that correctly support the resulting domain.**
