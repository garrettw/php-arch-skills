# Evaluating Event Sourcing: When to Use It and Why

> **When to read:** Deciding whether Event Sourcing is justified, comparing it with conventional persistence, piloting adoption, or explaining how authoritative event history addresses the dual-write problem.

## Domain Evolution and Capability Independence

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

## When Conventional Persistence Is More Appropriate

| Situation | Why Conventional Persistence May Be Better |
|---|---|
| Simple administrative CRUD | The application primarily needs latest values, with little meaningful historical behavior. |
| Static or reference data | Preserving every modification as an immutable business fact offers little value. |
| Simple preferences and configuration | Current state is normally sufficient. |
| Simple audit requirements | A conventional audit table or change log satisfies the requirement with less complexity. |
| No meaningful replay or temporal needs | There is no compelling reason to retain and interpret the complete state-transition history. |
| Operationally constrained teams | The team cannot reasonably maintain event versioning, replay, consistency, and event-store responsibilities. |

## Reasons That Are NOT Sufficient by Themselves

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

## Pilot Before Full Adoption

Prefer a small, low-consequence feature or bounded context with a finite lifecycle for a first implementation. Define an exit or rollback path, and avoid learning the core domain, a new modeling style, and new tooling all at once. Expand only when the pilot shows concrete value and the team can operate versioning, replay, consistency, and monitoring. Treat this as practical risk reduction, not a mandatory gate.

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

See [event-store-feeds-and-retention.md](event-store-feeds-and-retention.md) for durable event feeds and delivery guarantees.
