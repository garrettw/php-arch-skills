---
name: event-sourcing
description: Use this skill when evaluating, designing, or implementing Event Sourcing in PHP. Covers authoritative event history, event stores, streams, aggregates, command contexts (CCC/DCB), projections, snapshots, durable feeds, corrections, and PHP libraries. For outbox-only async delivery without event-sourced history, use reliable-messaging; for plain domain events, use domain-events.
---

# Event Sourcing for PHP Applications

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

Conventional persistence is usually better for CRUD, reference data, simple preferences, simple audit needs, and teams that cannot sustain event-store operations. Do not adopt Event Sourcing merely because the app uses domain events, CQRS, DDD, a broker, or needs scale. See [evaluation-and-rationale.md](references/evaluation-and-rationale.md) for the full comparison, domain-evolution rationale, pilots, and the dual-write explanation.

## Core Definition

Event Sourcing is a state-management and persistence pattern in which the authoritative source of truth is an append-only history of immutable events representing facts that have occurred in the system.

Instead of persisting only the latest state of an entity, the system records the events that produced that state. Current state is derived by processing the relevant events in order.

Two defining characteristics:

1. **The event history is authoritative.** Current state, projections, and snapshots are derived representations, not independent sources of truth.
2. **The event history informs future decisions.** Commands use relevant historical facts to determine whether new events may be recorded. The history is not merely an audit trail alongside an otherwise authoritative mutable model.

A system that writes audit records or publishes domain events while relying on mutable database records as its actual source of truth is not necessarily event-sourced.

A specialized product is not required. An append-only table in PostgreSQL, MySQL/MariaDB, or another relational database can implement Event Sourcing, provided it correctly supports the necessary persistence, retrieval, ordering, and concurrency guarantees.

**Do not assume Event Sourcing requires complex infrastructure.** A small append-only event log with conditional appends can be a legitimate starting implementation. Aggregates, tags, projections, snapshots, and specialized infrastructure are introduced when the domain or measured workload warrants them.

This skill is the canonical reference for authoritative event-history semantics. Event meaning and dispatch timing live in [domain-events](../domain-events/SKILL.md); durable delivery mechanics live in [reliable-messaging](../reliable-messaging/SKILL.md).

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

Pilot a small, low-consequence feature first and define an exit path; expand only when concrete value and operational capability are demonstrated. See [evaluation-and-rationale.md](references/evaluation-and-rationale.md).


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

- **Aggregate-based:** a command loads one aggregate stream, rebuilds state by replaying events, evaluates invariants, and appends with an expected stream version. Natural when invariants align with cohesive aggregates, but do not group everything sharing a noun into one.
- **Command-context consistency (CCC/DCB):** a command reads the historical facts it needs, derives a temporary decision model, and appends only if no relevant event has appeared since the queried position. Useful when capabilities have overlapping but distinct consistency needs. DCB is an emerging spec with day-two trade-offs; see [command-context-consistency.md](references/command-context-consistency.md).
- **Event-type-only consistency queries:** the simplest start for CCC; query by the event types that can affect the decision, without tags or payload indexes. Keep queries complete; a missing type breaks correctness while a broad query only causes false conflicts.
- **Selective/hybrid:** event-source only domains where preserved facts justify the cost; keep conventional persistence elsewhere and make authority boundaries explicit.

**Never implement conditional append as an unprotected check followed by an insert.** The append condition must be enforced atomically. On conflict, reload and re-evaluate; never blindly retry stale events.

## Key Principles

### Authoritative History and the Dual-Write Problem

Event Sourcing makes the business fact the authoritative persisted record; current-state views and projections become derived representations. That eliminates the local need to independently persist mutable state and a separate event describing the same change. It does not eliminate external broker delivery, duplicate-delivery handling, projection lag, or cross-database consistency. See [evaluation-and-rationale.md](references/evaluation-and-rationale.md) for the full dual-write analysis and business-language examples.

### Model Decisions, Not Database Operations

Name events in the past tense using ubiquitous business language (`OrderPlaced`, `OrderCancelled`, `StockReserved`), not CRUD operations (`OrderRowUpdated`). Keep one event per meaningful business decision, avoid one-event-per-field fragmentation, capture enough information to reconstruct state and decide again, and keep events immutable. See [modeling-events.md](references/modeling-events.md) for rules and granularity examples.

### Projections and External Interactions

- Projections are derived, rebuildable, deterministic, and free of external I/O.
- A projection used for command decisions must retain its event position and participate in conditional append validation.
- Update projection state and its checkpoint atomically when they share a transactional database.
- External effects (email, webhooks, payments) belong in reactors or process managers with reliable publication and idempotent consumers.
- Capture any external data needed for a decision in the event at decision time; never make replay depend on mutable external state.

See [event-store-feeds-and-retention.md](references/event-store-feeds-and-retention.md), [event-store-optimization.md](references/event-store-optimization.md), and the `reliable-messaging` skill.

### Corrections and Schema Evolution

Recorded facts are immutable. Correct a wrong projection by rebuilding it; correct a wrong business outcome with a compensating/correcting event; evolve schemas with explicit versions and pure upcasters; govern personal-data erasure and last-resort history migration explicitly. See [corrections-and-schema-evolution.md](references/corrections-and-schema-evolution.md).

### Stream Lifetime

A stream is a consistency/read boundary, not automatically an eternal container. Choose long-lived vs per-period/process streams deliberately; record explicit closing facts such as `PeriodClosed` when late changes must be governed. Summary events are business facts; snapshots are derived optimizations. See [event-store-feeds-and-retention.md](references/event-store-feeds-and-retention.md).

### PHP Implementation Starting Points

- **Aggregate or decider:** an aggregate records events internally and protects invariants in command methods; a decider separates pure `initialState`, `decide`, and `evolve` functions. The handler loads relevant history, invokes the decision, and appends conditionally. See [decider-pattern.md](references/decider-pattern.md).
- **Event store:** start with an append-only relational table that supports the required persistence, retrieval, ordering, and concurrency guarantees. See [event-store-schema-and-append.md](references/event-store-schema-and-append.md).
- **Durable feeds and workers:** use independent checkpoints, bounded batches, atomic projection/checkpoint updates, and at-least-once external delivery. See [event-store-feeds-and-retention.md](references/event-store-feeds-and-retention.md).
- **Optimization:** introduce tags, projections, snapshots, or distributed infrastructure only for measured bottlenecks. See [event-store-optimization.md](references/event-store-optimization.md).

## Boundaries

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

## Reference Usage

Read the focused reference before implementing or changing the relevant part of an event-sourced system:

| Task | Reference |
|---|---|
| Deciding whether Event Sourcing is appropriate, rationale, dual-write explanation, or piloting | [evaluation-and-rationale.md](references/evaluation-and-rationale.md) |
| Naming events or choosing payload and granularity | [modeling-events.md](references/modeling-events.md) |
| Designing command-context consistency, DCB queries, or event-type-only consistency | [command-context-consistency.md](references/command-context-consistency.md) |
| Implementing or reviewing event-store schema, event identity, isolation, or conditional appends | [event-store-schema-and-append.md](references/event-store-schema-and-append.md) |
| Implementing durable feeds, projection checkpoints, external publication, ordering, retention, worker lifecycle, or integration tests | [event-store-feeds-and-retention.md](references/event-store-feeds-and-retention.md) |
| Diagnosing performance, contention, false conflicts, projection costs, or scaling | [event-store-optimization.md](references/event-store-optimization.md) |
| Implementing a functional decider | [decider-pattern.md](references/decider-pattern.md) |
| Testing event-sourced aggregates | [testing-event-sourced-aggregates.md](references/testing-event-sourced-aggregates.md) |
| Correcting historical data or evolving event schemas | [corrections-and-schema-evolution.md](references/corrections-and-schema-evolution.md) |
| Designing snapshots or comparing Memento with event sourcing | [memento-pattern.md](references/memento-pattern.md) |
| Comparing PHP Event Sourcing libraries | [php-libraries.md](references/php-libraries.md) |

Do not rely on this main skill alone when implementing concurrency-sensitive event-store infrastructure or reliable external publication. Read the focused reference and verify the guarantees of the actual database and messaging infrastructure.

## Related Skills

| Skill | Relationship |
|---|---|
| [domain-events](../domain-events/SKILL.md) | Domain events are individual facts. Event Sourcing persists an authoritative history of facts. |
| [php-domain-modeling](../php-domain-modeling/SKILL.md) | Event-sourced domains can use aggregates, but invariants must always be protected by an appropriate consistency boundary. |
| [persistence-patterns](../persistence-patterns/SKILL.md) | The event store is an infrastructure adapter; per-ORM transaction and callback rules are canonical in [transaction-boundaries.md](../persistence-patterns/references/transaction-boundaries.md). |
| [application-layer](../application-layer/SKILL.md) | Command handlers coordinate historical reads, decisions, and persistence. |
| [reliable-messaging](../reliable-messaging/SKILL.md) | Canonical source for delivery guarantees, outbox/inbox, retries, idempotency, ordering, and duplicate handling. |

### Related Patterns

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
