---
name: domain-events
description: Use this skill when introducing domain or integration events, deciding dispatch and transaction timing, or implementing record-then-publish in PHP apps. Covers event naming, payloads, delivery timing, and cross-context contracts. For outbox relays, retries, idempotency, and async consumers, use reliable-messaging; for event-sourced history, use event-sourcing.
---

# Domain Events in PHP Applications

## When to Use Domain Events (and When NOT To)
Domain events add indirection that must justify its cost. Use them when facts need multiple decoupled reactions, a same-transaction in-process reaction, durable eventual consistency, or a history of meaningful changes. Skip them for simple single-step operations and for one known synchronous collaborator where a direct call is clearer.

| Use Domain Events For                               | Use Direct Calls For                                  |
|-----------------------------------------------------|-------------------------------------------------------|
| Facts with multiple decoupled in-process or downstream reactions | Single-step operations or one known required reaction |
| Same-context reaction that must commit or fail atomically with the producer (in-process handler, same DB) | Same-context synchronous updates where a direct call is clearer |
| Cross-context fact sharing via a versioned integration contract (not an internal domain event class) | CRUD, read-only, or one-off operations |
| Event-driven history or integration where delivery must be durable (replay/temporal needs require durable history/event store, not domain events alone) | Simple audit needs that a table or change log satisfies |

**Start without events.** Introduce them only when coupling or consistency becomes a real problem.

## System Overview
Domain events are past-tense facts inside a bounded context. The event's meaning is separate from how it is delivered: same-transaction in-process dispatch, best-effort after commit, or durable publication through an outbox, event feed, or broker. Integration events are versioned contracts for facts crossing a context boundary; they are not internal domain event classes.

## Numbered Workflows

### 1. Deciding to Introduce an Event
If evaluating whether a new behavior should be triggered by an event:
1. **Check for multiple or downstream needs.** Does another context need to know that a fact occurred? Use a published integration contract. Do multiple in-process reactions need decoupling from the caller? Consider a domain event.
2. **Check whether the reaction must be atomic.** Must the reaction commit or fail with the producing decision in the same database transaction? Use a same-transaction in-process handler (workflow 3), or a direct call if there is only one known reaction. Do not perform external I/O inside the transaction.
3. **Check whether delay or failure isolation is acceptable.** Should the reaction happen after commit, possibly later or retried, without blocking or rolling back the producer? If losing it is harmless inside the same context, best-effort after commit may fit; otherwise use durable outbox/event-feed delivery.
4. **Skip events when a direct call is clearer.** For logging or a synchronous internal call with one known handler, do not add event indirection.

### 2. Defining the Event
If creating a new domain event class:
1. **Name it in the past tense.** Use business terms (e.g., `OrderPlaced`, `EnrollmentCompleted`), not CRUD terms (`StudentRecordUpdated`).
2. **Keep the payload lean.** Carry IDs and the specific facts that changed.
3. **Ensure immutability.** Once created, the event cannot be changed. No setters.
4. **Prefer one aggregate per transaction.** If a business invariant genuinely requires immediate atomicity across more than one aggregate in the same local database, a same-transaction in-process handler (or the application handler's transaction) may enforce it. Never assume atomicity across independent databases or stores. Where intermediate states are acceptable, use durable events/processes with explicit failure handling (see `persistence-patterns` transaction boundaries and `event-sourcing` command contexts).
5. **Keep envelope metadata at the boundary.** Message/event ID, occurred time, schema version, and correlation/causation belong to the outbox, message, or event-store envelope, not necessarily every domain event class.
6. **Exclude infrastructure and personal data.** No ORM entities, framework request objects, or unnecessary personal data in payloads.

### 3. Implementing the Record-Then-Publish Pattern
If implementing an aggregate that produces events:
1. **Record.** The domain object creates the event and holds it internally in an array of pending events. In the decider style, the domain function returns the new events instead of holding them; the handler then persists and dispatches/publishes them as below.
2. **Choose the timing and delivery path.**
   - **Same-transaction in-process.** Use only when the reaction must be atomic with the producer, handlers share the same database/transaction, and decoupling is worth it. The application handler invokes in-process handlers after the domain decision and before commit. Handlers mutate same-context state only, may throw to roll back the transaction, and must not send email, call HTTP/payment APIs, or perform other irreversible external I/O. If one known reaction is required, prefer a direct call. Dispatch here is not publication. Coordinate at the application transaction boundary; never dispatch from ORM lifecycle callbacks, listeners, model events, or save hooks, and make flush/commit ordering explicit. ORM-specific transaction and callback rules are canonical in [transaction-boundaries.md](../persistence-patterns/references/transaction-boundaries.md).
   - **Best-effort after commit.** Only for same-context reactions whose loss is harmless. Never use for cross-context or must-deliver effects. Framework after-commit hooks (Laravel `after_commit` / `afterCommit()`, Symfony `DispatchAfterCurrentBusStamp`) only defer handling until commit; they are not a durable outbox and can still lose events on a crash.
   - **Durable publication/integration.** In one transaction, save state and write events to an outbox (conventional persistence) or append them to authoritative event history (event sourcing). A separate relay/feed publishes after commit, at least once; consumers are idempotent (see `reliable-messaging`).
3. **Publish only committed facts.** Never publish before the commit, and never commit and then publish without an outbox or authoritative history when a lost event would matter. Dispatching to same-transaction in-process handlers is not publication.
4. **Reference Examples.** See [Event Examples](references/event-examples.md) for structural patterns.

### 4. Handling Cross-Context Ownership (Integration Events)
If passing events between bounded contexts:
1. **Own and publish in the source context.** The context that owns the fact publishes a versioned contract for it (e.g., `Billing` owns `SubscriptionPaid` and publishes `SubscriptionPaidV1`).
2. **Translate to an integration contract.** Translate the internal domain event into a contract with primitive values, a stable type/ID, and explicit versioning (for example in the outbox relay or publisher). Do not expose internal domain classes.
3. **Place the contract where consumers can depend on it.** Published, versioned contracts are a Published Language; keep them in a `Contracts` or published-language namespace owned by the publishing context, not in the Shared Kernel model code. Consumers depend only on the contract, never on the source context's domain classes.
4. **Consume in the target context.** The consuming context translates the contract into a local command (e.g., `Entitlements` consumes `SubscriptionPaidV1` and issues `GrantAccessCommand`) and handles duplicates idempotently. In a monolith, cross-context integration can also be a synchronous published API; use outbox/event feed when delivery is durable and asynchronous.

## Testing Events
- Test that the aggregate or decider records the expected event for the business decision.
- Test that a same-transaction in-process handler failure rolls back producer state; test that post-commit/async failure does not roll back and instead relies on retry/compensation/idempotency.
- Test that state and outbox writes commit or roll back together, that the relay can duplicate or crash, and that consumers deduplicate.
- Test contract translation and duplicate delivery on the consumer side. See the testing references in `event-sourcing` and `testing-strategy`.

## Boundaries

### Always Do
- Always record events first, and dispatch or publish only through the chosen path. Never publish a domain event directly from deep within a domain object.
- Always choose delivery timing explicitly; same-transaction dispatch must stay inside the same database transaction.
- Always use the ubiquitous language to name events.
- Always keep payloads lean and free of ORM entities, framework request objects, and unnecessary personal data.

### Ask First
- Ask before adding an event listener that executes heavy business logic directly inline. Prefer a direct call, an explicit same-transaction handler, or a queued handler according to atomicity and failure needs.
- Ask before adding a same-transaction in-process handler that spans aggregates or performs non-trivial side effects. Prefer an explicit application handler, direct call, or durable path when decoupling is not needed.

### Never Do
- Never pass ORM entities or framework request objects inside an event payload.
- Never allow a listener to modify the event payload.
- Never attempt to roll back an already committed fact or producer transaction from a post-commit, asynchronous, or integration listener; use compensation or correction. Same-transaction in-process handlers may throw to roll back by design, but must not perform irreversible external I/O or swallow failures.
- Never rely on best-effort post-commit in-memory dispatch for an event that must not be lost.
- Never use an event as a disguised command when one handler must execute and may reject; use a command or direct call.
- Never let one context import another context's domain classes to consume its events.
- Never put personal data in event payloads, contracts, or logs unless required and appropriately protected.

## Reference Usage

| Task | Reference |
|---|---|
| See event shape, record-then-publish, transaction timing, and cross-context integration contract examples | [event-examples.md](references/event-examples.md) |

## Related Skills
- [reliable-messaging](../reliable-messaging/SKILL.md): transactional outbox, duplicate delivery, retries, idempotency, and process managers.
- [persistence transaction boundaries](../persistence-patterns/references/transaction-boundaries.md): commit ownership, same-transaction work, and outbox motivation.
- [event-sourcing](../event-sourcing/SKILL.md): authoritative event history, feeds, projections, and corrections.
