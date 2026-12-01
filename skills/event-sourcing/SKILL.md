---
name: event-sourcing
description: Use this skill when evaluating, designing, or implementing Event Sourcing in a PHP application. Triggers on questions about event stores, event streams, aggregates, command contexts, projections, snapshots, event replay, temporal queries, consistency boundaries, CQRS with event sourcing, or PHP event-sourcing libraries (Ecotone, Prooph, EventSauce, Patchlevel). Explains Event Sourcing as an authoritative, immutable history of business facts; distinguishes event-oriented domain modeling from event-sourced persistence, and evaluates when Event Sourcing provides sufficient architectural value versus when conventional persistence is more appropriate. Covers both aggregate-based and command-context approaches to consistency.
---

# Event Sourcing for PHP Applications

## Core Definition

Event Sourcing is a state-management and persistence pattern in which the authoritative source of truth is an append-only history of immutable events representing facts that have occurred in the system. Instead of persisting only the latest state of an entity, the system records the events that produced that state; current state is derived by processing the relevant events in order.

Two defining characteristics:

1. **The event history is authoritative.** Current state, projections, and snapshots are derived representations, not independent sources of truth.
2. **The event history informs future decisions.** Commands use the relevant historical facts to determine whether new events may be recorded. The history is not merely an audit trail appended alongside an otherwise authoritative mutable model.

A system that writes audit records or publishes domain events while relying on mutable database records as its actual source of truth is not necessarily event-sourced.

A specialized product is not required: an append-only table in PostgreSQL or another relational database can implement Event Sourcing, provided it correctly supports event persistence, retrieval, ordering, and the consistency guarantees the application requires.

## Event Sourcing Is Not

Related concepts, but separate architectural decisions:

- **Event-driven development:** modeling business behavior around meaningful events is useful independently of how state is persisted.
- **Domain events:** represent facts about business activity; they can be published on a bus or used without Event Sourcing, and event-store records are not automatically integration messages.
- **CQRS:** optional in both directions. That said, Event Sourcing naturally enables CQRS — the write model is the event stream, projections are the read models.
- **Eventual consistency:** projections may update synchronously or asynchronously; Event Sourcing does not inherently require it.
- **Microservices:** an event-sourced application can be a conventional monolith using a single relational database.
- **Aggregates:** aggregate-based event streams are one implementation approach, not a prerequisite.

Event Sourcing determines how authoritative application state is persisted. It does not dictate deployment architecture, messaging infrastructure, or the object model.

## Architectural Stance

**Model business behavior explicitly. Choose event-sourced persistence when preserving business facts as the authoritative record provides sufficient value. Default to event-oriented domain modeling, not automatically to event-sourced persistence.**

Do not begin domain design by assuming database tables and CRUD operations accurately represent the business. Understand the decisions, processes, events, and information needs first. Meaningful domain events, decision-oriented commands, and independently defined read models are valuable even when conventional relational persistence is ultimately selected.

## When to Use Event Sourcing (and When NOT To)

Evaluate Event Sourcing as a first-class architectural option; do not restrict its consideration to explicit audit or historical-query requirements. The motivations below are not mutually exclusive — the strongest candidates benefit from several simultaneously.

| Motivation | Why Event Sourcing Helps |
|---|---|
| Complete audit history | Every accepted state change is recorded as an immutable fact, not reconstructed from mutable records or separate audit tables. |
| Temporal queries | Historical state can be reconstructed at any point in the recorded timeline. |
| Business process evolution | New process steps and capabilities can consume existing facts without rewriting historical records. |
| Independent domain capabilities | Different capabilities derive their own decision-specific state from shared immutable facts, without one centralized mutable entity model. |
| Explainability and debugging | The system can explain how it reached its current state from the decisions and events that produced it. |
| Replay and recovery | Projections can be rebuilt, alternative read models created, and corrected processing logic applied to historical facts. |
| Complex business lifecycles | Multi-step processes, corrections, reversals, and state transitions are represented explicitly instead of hidden in successive record updates. |
| Multiple projections | Different read models derive from the same history without making any one authoritative. |
| Preservation of business intent | Events record what actually happened, rather than the differences between two database records. |

### Domain Evolution and Capability Independence

This motivation goes beyond traditional audit and temporal-query arguments. Consider a vehicle-rental business that initially runs `Acquire → Receive → Infleet → Release` and later introduces a mandatory inspection: `Acquire → Receive → Inspect → Infleet → Release`.

- **Entity-centric design:** adding the step can require changes to shared entity structures, centralized lifecycle logic, and every capability that depends on them.
- **Event-oriented, event-sourced design:** the new capability records a `VehicleInspected` fact; the infleet capability incorporates that fact into its own decision context. Receiving and inspection need not share a universal Vehicle object containing every property and transition — each capability derives the state it needs from the historical facts relevant to its own decisions.

This is particularly valuable when a business expects to acquire new processes and capabilities over time. However, the benefit is not exclusive to Event Sourcing: well-designed event-oriented systems with conventional persistence can also support independent capabilities. Event Sourcing makes immutable facts the shared foundation and can make the architecture more natural, but it does not automatically guarantee independent capabilities or eliminate coupling.

Historical compatibility matters when introducing new capabilities: existing records may predate a new event type. Decide whether historical baseline events, explicit initialization, migration, or a transition policy is needed. Never silently assume that an event absent from the history means the business condition was never satisfied.

### When Conventional Persistence Is More Appropriate

| Situation | Why CRUD / Conventional Persistence May Be Better |
|---|---|
| Simple administrative CRUD | The application primarily needs latest values, with little meaningful historical behavior. |
| Static or reference data | Preserving every modification as an immutable business fact offers little value. |
| Simple preferences and configuration | Current state is normally sufficient. |
| Simple audit requirements | A conventional audit table, change log, or database history mechanism satisfies the requirement with less complexity. |
| No meaningful replay or temporal needs | No compelling reason to retain and interpret the complete state-transition history. |
| Operationally constrained teams | The team cannot reasonably maintain event versioning, replay, consistency, and event-store responsibilities. |

### Reasons That Are NOT Sufficient by Themselves

Do not adopt Event Sourcing merely because: the application uses domain events; it publishes messages to a broker; it needs CQRS; it uses DDD or aggregates; it may eventually need an audit trail; it needs to scale; it has complex business logic that does not benefit from preserved history; Event Sourcing is perceived as more modern; or the team wants to future-proof without identifying concrete benefits.

## Decision Workflow

When evaluating whether to event-source a domain, bounded context, or application:

1. **Understand the business behavior.** Identify meaningful decisions, business facts, processes, and state-transition rules. Do not assume the database schema is the domain model.
2. **Evaluate historical value.** Would preserving every accepted fact provide meaningful auditability, temporal queries, explainability, or replay?
3. **Evaluate domain evolution.** Is the business likely to introduce capabilities or process steps that would consume historical facts independently of existing ones?
4. **Evaluate modeling independence.** Would capabilities benefit from deriving their own decision-specific state rather than sharing a centralized mutable entity model?
5. **Evaluate projection value.** Are there multiple meaningful read models or future consumers that would benefit from rebuilding or reinterpreting the history?
6. **Evaluate long-term responsibilities.** Can the team support event schema evolution, consistency guarantees, replay, projections, privacy requirements, and operational monitoring?
7. **Compare alternatives.** Could conventional persistence with domain events, audit tables, an outbox, or explicitly modeled workflows deliver the same benefits at substantially lower cost?
8. **Choose the appropriate scope.** Event-source the application, bounded context, process, or aggregate only where benefits justify costs.

If none of the motivations provides meaningful value, use conventional persistence. Do not assume an entire application needs one persistence strategy — selective Event Sourcing is valid, provided ownership, integration, and consistency boundaries are explicit.

## Core Concepts

- **Event:** an immutable fact describing something that happened in the past and caused a state transition. Past-tense naming (`OrderPlaced`, `PaymentReceived`, `VehicleInspected`). An event is not a command, intention, or instruction.
- **Event history / stream:** an ordered sequence of events from which relevant state can be derived. Streams may partition by aggregate, process, entity, or another logical key — a stream need not correspond to a DDD aggregate. Ordering and concurrency semantics must be explicit and supported by the persistence mechanism.
- **Event store:** the infrastructure that persists and retrieves the authoritative history. Must support: appending immutable events; retrieving events in the order required to reconstruct state; identifying events and their streams; enforcing the application's concurrency requirements; the queries needed to construct command contexts and projections; and subscribing to (or polling for) new events, which feeds projections and reactors. It is an infrastructure component, not a domain service.
- **Aggregate:** an optional DDD consistency boundary grouping related entities and value objects under a root. In aggregate-based Event Sourcing, each aggregate typically has its own stream and rebuilds state by replaying it. Event Sourcing does not require aggregates.
- **Command context:** the information required to make a particular business decision, derived from the relevant historical facts. Consistency boundaries can be drawn around the facts relevant to a decision rather than around a permanent object or aggregate structure.
- **Projection:** a derived read model built by processing events. Query-friendly; multiple projections may interpret the same events differently. Never the authoritative source of truth.
- **Snapshot:** a cached representation of derived state at a particular event position. An optional optimization to reduce replay length, not a fundamental requirement.
- **Reactor / process manager:** responds to recorded events by initiating further actions, coordinating multi-step processes, or interacting with external systems. Separate from deterministic event application and projection building.

## Architectural Approaches

There is no single mandatory object model or consistency-boundary strategy. Choose the approach that best represents the domain's actual invariants.

### 1. Aggregate-Based Event Sourcing

The traditional DDD approach:

1. A command identifies the aggregate to modify.
2. The aggregate's event stream is loaded and its state rebuilt by replaying events.
3. The aggregate evaluates the command and protects its invariants (e.g., an order cannot be paid twice).
4. New events are recorded and appended only if the expected stream version still matches.

On a conflict, reload the stream and re-evaluate the command — never blindly retry an append using a stale decision. This provides a clear consistency boundary around the aggregate stream.

Use when: the domain naturally has well-defined consistency boundaries; commands operate on relatively cohesive business entities; invariants can be protected within a single aggregate; stream-level optimistic concurrency is appropriate.

Do not automatically group everything sharing a noun into one aggregate. Two commands involving a Customer may require completely different information and protect unrelated business rules.

### 2. Command-Context Event Sourcing

Alternatively, define consistency boundaries around the facts each individual command needs:

1. Identify the historical facts relevant to the decision.
2. Derive a temporary state representation from those facts.
3. Apply the business rules and produce new events.
4. Append the events only if the relevant event context has not changed since it was read.

No permanent, centralized aggregate object is required; different capabilities can derive different representations from the same event history. For example, `InfleetVehicle` needs to know whether a vehicle has been received and inspected, while `ReleaseVehicleForRental` needs to know whether it is in the fleet and available. Each command derives its own required state instead of depending on a universal Vehicle aggregate. Especially useful when the business has many capabilities with overlapping but distinct information and consistency requirements.

**Important:** querying historical events and then appending is not sufficient to protect consistency. The event store must atomically ensure that no relevant events changed between context retrieval and append — via event tags, indexes, query filters, locking, or transactional database constraints, depending on the implementation. A conventional expected-stream-version check does not provide fine-grained command-context consistency. Use this approach only when the store can reliably enforce the required conditional append semantics.

### 3. Selective / Hybrid Event Sourcing

Event-source some domains and use conventional persistence for others — e.g., event-sourced payment records, a conventional relational product catalog, CRUD user preferences, and outbox-based integration between contexts. Often preferable to forcing a single strategy across unrelated business capabilities. Make the authoritative persistence mechanism explicit for each piece of state, and avoid dual-write architectures in which mutable records and event streams both claim authority.

## Modeling an Event-Sourced Domain

### Designing Events

1. **Model decisions, not database operations.** An event expresses a meaningful business fact, not a row update. Ask what the business actually did and why. If you cannot describe an event without saying "and," it might be two events.
2. **Capture sufficient information.** Events must contain the facts needed to reconstruct state and make future decisions without relying on mutable external data.
3. **Preserve business intent.** Prefer `OrderCancelled` over `OrderUpdated` when cancellation is the meaningful decision.
4. **Avoid property-update fragmentation.** One event per field (`CustomerStreetChanged`, `CustomerZipChanged`) shreds a single decision into meaningless pieces that subscribers must stitch back together.
5. **Avoid indiscriminate whole-record events.** A generic event carrying the entire record on every update discards intent and forces subscribers to diff state to discover what happened.
6. **Match granularity to the actual decision.** Use coarse events when one action genuinely produces the whole record (`CustomerImported`, `CustomerSynced` from an external CRM) — do not invent fine-grained intent you did not witness. Use fine-grained events for distinct partial decisions you control (`CustomerEmailChanged`, `CustomerMoved`). If the business treats a multi-field change as one decision, one `CustomerProfileEdited` event is correct.
7. **Listen to the consumers.** If multiple event types always receive identical handling with no independent business meaning, they probably want to be one event.
8. **Use ubiquitous language, past tense.** Names understandable to developers and domain experts (`CustomerMoved`, not `UpdateAddress`); prefix with the aggregate where helpful (`customer.moved`). A generic `customer.updated` is the loudest smell — it names no decision and discards intent.

| Poor Modeling | Better Modeling |
|---|---|
| `CustomerUpdated` on every update | `CustomerEmailChanged`, `CustomerRelocated`, or `CustomerProfileEdited` |
| `OrderRowUpdated` | `OrderItemAdded`, `OrderConfirmed`, or `OrderCancelled` |
| One event per field regardless of intent | One event per meaningful business decision |
| One enormous event containing every field | Events containing the information relevant to the actual decision |

### Capturing External Information

If a decision depends on information outside the event-sourced domain (an exchange rate, a credit check, a lookup), fetch it through a gateway while handling the command — before deciding — and record the relevant result in the event's payload. Replay then reads it from the event, with no cache and no repeated call. Never make historical replay depend on today's exchange rate, the current product catalog, or a mutable external API. Store the necessary facts and identifiers — not entire external objects — balancing replay completeness, payload size, and privacy.

### Event Identity and Metadata

Consider recording: a unique event identifier; event type and schema version; timestamp of the recorded fact; relevant aggregate, stream, process, or entity identifiers; correlation and causation identifiers; actor or source when auditability requires it; and the business data needed for reconstruction and future decisions. Distinguish occurrence time from recording time when they can differ, and keep sensitive information out of metadata unless required.

## Consistency and Concurrency

A command must never record events based on historical information invalidated by concurrent changes. Both approaches above enforce this at append time; a simple read followed by an unconditional insert is vulnerable to race conditions in both.

### Cross-Boundary Invariants

When a business rule depends on facts spanning multiple streams or capabilities, decide explicitly how consistency is protected: a wider command context; a transaction spanning the required records; database constraints or locking; a dedicated coordination process; or an explicit multi-step workflow with compensating actions. Do not casually split an invariant across independently updated projections and assume the system remains strongly consistent.

## Building and Maintaining Projections

1. Subscribe to the relevant event types.
2. Transform events into the projection's required representation. Transformation logic must be deterministic and free of external I/O; database writes belong in the projection's persistence infrastructure, not in the state-transition logic.
3. Make the projection rebuildable from the authoritative event history, and track progress or checkpoints so processing can resume safely.
4. Handle duplicate delivery. Assume at-least-once when processing is asynchronous: an increment may double-count if processed twice, so use event identifiers, checkpoints, transactional writes, or deterministic replacement operations.
5. Make ordering assumptions explicit, especially for projections combining events from multiple streams.

**Rebuilding:** when a projection contains incorrect data, correct the projection logic, discard or replace the derived state, replay the relevant events, and verify the result. A rebuild must not accidentally trigger emails, payments, webhooks, or other external side effects. Full rebuilds must produce the same result as incremental processing.

**Synchronous vs. asynchronous is a product decision:** synchronous projections support immediate read-your-writes; asynchronous projections decouple writes and reads but introduce observable lag (a command can return a write-side representation until the read projection catches up). Do not introduce eventual consistency automatically just because Event Sourcing is used.

## Handling Snapshots

Snapshots are an optimization, not a requirement. Introduce them only when reconstructing state from the full history becomes demonstrably expensive — long, high-frequency streams are the usual trigger. Base the decision on actual stream length, event-processing cost, load characteristics, and acceptable reconstruction latency, not an arbitrary fixed event count.

When implementing snapshots:

1. Record the event position or version the snapshot represents.
2. Reconstruct state from the latest valid snapshot, replaying only the events after that position.
3. Keep snapshot state compatible with the current event-processing logic, and retain the ability to rebuild snapshots from authoritative events — asynchronously, in the background, never blocking the write path.

Snapshots are disposable derived data. Never treat them as the authoritative record.

## Managing External Interactions and Side Effects

Event application and historical reconstruction must be deterministic: no network requests, no current-clock access, no external service calls. There is no need for a replay-mode flag inside the domain model if event application is genuinely side-effect free.

1. **Separate decisions from reactions.** Recording an event and reacting to it are separate operations.
2. **Run side effects in reactors or process managers** fed by the outbox or a live subscription — emails, webhooks, payments, and calls to other systems never belong inside `apply()`, projections, or rebuilds. Configure side-effect subscribers so they never run when projections are rebuilt or streams are replayed — for example, start them from the current position when deployed.
3. **Use reliable publication.** Prefer an outbox or another mechanism guaranteeing events are not published before their persistence succeeds. A committed event does not guarantee delivery of its external effect; side effects need their own delivery, retry, and failure-handling policies.
4. **Make consumers idempotent.** At-least-once delivery means subscribers can still see an event twice; deduplicate durably (see `reliable-messaging`).

## Testing Event-Sourced Applications

Domain-level tests need no infrastructure: construct in memory, apply events, assert on events and state — given a history, a command records the expected events; given events, the aggregate reaches the expected state; commands violating invariants are rejected. For command-context implementations, also assert the derived context and that irrelevant events do not influence the decision; test concurrency assumptions separately from pure decision logic.

Integration tests verify what in-memory tests cannot: event-store persistence, conditional append semantics, transactions, publication guarantees, replay after code changes, rebuild-equals-incremental, idempotency, and upcasting.

See [testing-event-sourced-aggregates.md](references/testing-event-sourced-aggregates.md) for PHP examples and further test categories.

## Correcting Mistakes and Evolving Event Schemas

Recorded facts are immutable. Distinguish an incorrect interpretation of history, an incorrect business outcome, and an incorrectly represented fact:

- **Projection wrong:** fix the projection logic, discard the derived state, and rebuild from the events. Never modify source events to repair derived state.
- **Business outcome wrong:** append a correcting or compensating event (`PaymentRefunded`, `InvoiceAmountCorrected`, `InventoryAdjustmentRecorded`) so the history records both the mistake and the fix, with actor and reason.
- **Schema outdated:** prefer backward-compatible additions; for breaking changes, add a schema version and a pure upcaster that converts old events as they are read — never rewrite stored payloads.
- **Semantics changed:** prefer a new event type over silently redefining an existing historical one; renaming a class or property is not harmless when events have been stored for years.
- **Personal data erased:** minimize at design time; use crypto-shredding (encrypt per person, delete the key), anonymization, tombstoning, or governed retention — validated against actual legal obligations first.
- **Stream unusable (last resort):** an explicit, audited migration into a new stream, preserving provenance and requiring approval. Never silently rewrite or delete stored events.

See [corrections-and-schema-evolution.md](references/corrections-and-schema-evolution.md) for details, including a PHP upcaster example.

## PHP Implementation Guidance

### Two Implementation Styles

Choose one per aggregate or capability; the rules above apply to both.

**Object aggregate:** a class that records events internally (`$this->recordThat(new OrderPaid(...))`) and never dispatches them itself, exposes them for persistence (`releaseEvents()`), and rebuilds state by applying events in order via `apply()` / `whenXxx()` handlers or a `reconstituteFrom(array $events)` factory. Invariants are protected in command/action methods. Familiar, and integrates naturally with traditional PHP DDD applications.

**Decider:** three pure functions — `initialState()`, `decide(command, state) → events` (makes every decision and enforces invariants), and `evolve(state, event) → state` (folds an event into state, never decides). The handler loads events, folds them with `evolve`, calls `decide`, and appends the result with the expected version. Decisions and reconstruction are side-effect free by construction, suiting rule-heavy cores and engines. See [decider-pattern.md](references/decider-pattern.md) for a full PHP example.

Use immutable event classes, appropriate PHP types, and explicit error handling; actual interfaces depend on the chosen event-store implementation.

### Event Store Implementation

A specialized event store is not mandatory: a small interface over an append-only relational table (event ID, stream ID, type, schema version, payload, metadata, stream version, recorded timestamp) is often sufficient. The conditional append must be protected transactionally — never a separate read followed by an unconditional insert. See [event-store-implementation.md](references/event-store-implementation.md) for a PostgreSQL schema and conditional-append example.

### Libraries

Do not introduce a framework or library simply because the application uses Event Sourcing — a small interface over a relational event store may be sufficient. For a comparison of EventSauce, Ecotone, and Patchlevel Event Sourcing, see [php-libraries.md](references/php-libraries.md). Verify current maintenance, supported PHP versions, framework compatibility, and concurrency guarantees before choosing.

## Boundaries and Rules

### Always Do
- Always treat the event history as the authoritative source of truth; current state is derivable, and projections and snapshots are never authoritative without it.
- Always represent events as immutable facts with past-tense names.
- Always ensure future decisions are based on the relevant authoritative history.
- Always capture the external data needed to make historical decisions reproducible — in event payloads at decision time, and only what is needed.
- Always enforce concurrency guarantees when appending events.
- Always make projections rebuildable from the event history.
- Always keep event application deterministic and free of external I/O.
- Always separate external side effects from event application and projection rebuilding.
- Always make asynchronous consumers idempotent.
- Always distinguish business corrections from corrections to derived state.
- Always version and govern event schemas.
- Always make the authoritative persistence boundary explicit in hybrid systems.
- Always select consistency boundaries based on actual business invariants.

### Ask First
- Ask before introducing Event Sourcing into a simple CRUD application without an identified architectural benefit — the operational complexity (event store, projections, snapshots, replay infrastructure) is hard to justify for one stream.
- Ask before replacing conventional persistence across an entire application when only a particular domain benefits.
- Ask before imposing aggregate-based consistency when business invariants do not naturally align with aggregate boundaries.
- Ask before introducing command-context consistency when the chosen event store cannot guarantee atomic conditional appends.
- Ask before introducing asynchronous projections when the product requires immediate read-your-writes behavior.
- Ask before adding external side effects without defining retry, idempotency, and replay behavior — including how subscribers behave when projections are rebuilt or the subscriber is redeployed.
- Ask before coupling Event Sourcing to a specific framework, message broker, or event bus; keep the event store interface minimal.
- Ask before storing large or sensitive payloads in events.
- Ask before introducing snapshots without evidence that reconstruction costs justify them.
- Ask before making a breaking event schema change.
- Ask before any migration that rewrites or transforms authoritative event history.

### Never Do
- Never treat a projection or snapshot as the source of truth; if lost or corrupted, rebuild it from the event history.
- Never confuse an audit log or an outbox with Event Sourcing.
- Never assume Event Sourcing requires CQRS, eventual consistency, microservices, a message broker, or aggregates.
- Never assume every event stream must correspond to a DDD aggregate.
- Never append events without protecting the command's consistency requirements; never let a command commit on a stale context.
- Never edit or delete recorded events as an ordinary correction mechanism — by handler, migration, or hand-written SQL. Correct with new events, projection rebuilds, upcasters, or crypto-shredding.
- Never make historical replay depend on mutable external data or current infrastructure state.
- Never let external side effects (email, HTTP calls) fire during event application, replay, or projection rebuilding.
- Never let duplicate event processing silently duplicate business effects.
- Never use generic CRUD-shaped events when meaningful business facts are available; never split a single business decision into meaningless property-change events.
- Never introduce eventual consistency without evaluating its user-visible consequences.
- Never introduce distributed infrastructure solely because an application is event-sourced.
- Never assume crypto-shredding automatically satisfies privacy or regulatory obligations.
- Never write domain logic in an event store or projection; projections transform events into read shapes, they do not enforce invariants.

## Relationship to Other Skills

| Skill | Relationship |
|---|---|
| `domain-events` | Domain events are individual facts; Event Sourcing persists an authoritative history of such facts. Domain events do not require Event Sourcing, and event-store records are not automatically integration messages. |
| `php-domain-modeling` | Event-sourced domains can use DDD aggregates, but aggregates are not mandatory; invariants must still be protected by an appropriate consistency boundary. |
| `persistence-patterns` | The event store is an infrastructure adapter; conventional and event-sourced repositories have different persistence semantics, but both follow dependency inversion. |
| `application-layer` | Command handlers coordinate loading historical facts, executing decisions, and persisting events; publish after commit via an outbox or reliable subscription. The difference is in the repository implementation. |
| `reliable-messaging` | Delivery guarantees, idempotency, retries, and duplicate handling are essential when event-sourced systems feed external consumers. |

## Related Patterns

- **CQRS:** separates command and query responsibilities; optional with Event Sourcing.
- **Outbox Pattern:** reliable publication of committed changes to external consumers.
- **Saga / Process Manager:** coordinates multi-step workflows across independent transactional boundaries.
- **Compensating Transactions:** correct business outcomes without rewriting historical facts.
- **Functional Core / Imperative Shell:** keeps domain decisions deterministic, separate from infrastructure.
- **Event Modeling:** identifies events, commands, views, and process flows independently of the persistence decision.
- **Memento:** snapshots capture and restore state; Event Sourcing reconstructs state from the authoritative history, with snapshots as optional optimizations. See [memento-pattern.md](references/memento-pattern.md).

The central architectural principle: understand what happens in the business, preserve meaningful facts when doing so provides lasting value, and choose the simplest consistency and persistence mechanisms that correctly support the resulting domain.
