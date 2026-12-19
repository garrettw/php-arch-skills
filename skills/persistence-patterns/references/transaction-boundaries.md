# Transaction & Flush Boundaries

A Unit of Work (Doctrine's `UnitOfWork`, Cycle ORM's transaction/Unit of Work, or an equivalent in another Data Mapper) defers writes and flushes them together. Active Record ORMs such as Eloquent, CakePHP, and Yii have no Unit of Work in that sense: each `save()` writes immediately, so atomicity exists only if you wrap the writes in an explicit transaction. Either way, the trap is treating the ORM's **default flush or save timing** as your transaction boundary. Transaction boundaries are a **business decision**, not an ORM default.

For an Active Record ORM, read each "flush" step below as "perform the explicit saves and complete the transaction." Ensure one explicit transaction covers both the model writes and any same-transaction handler work. The ownership, ordering, and commit-visibility rules are the same; only the persistence call differs.

With Doctrine, after a flush failure and rollback, discard the closed `EntityManager` rather than reusing detached entities. This file is the canonical reference for ORM transaction boundaries and lifecycle-callback caveats.

## The Core Rule
The application/handler — not the ORM, not the framework's request-end auto-flush — owns *when* a commit happens. Persist explicitly wherever the workflow genuinely needs a commit point.

## Default: One Flush Per Use Case
For a single business operation (load aggregate → mutate → persist), flush **once** at the end:
- Either the whole unit commits, or none of it does — no orphaned rows, no partial state.
- `flush()` still throws on failure; wrap it in a transaction and surface the exception. Errors are *deferred to commit*, not *lost*.
- This is the point of the UoW: consistency across the user and their related rows.

## Flush Is Not Commit
A flush inside an open transaction sends SQL on the current connection, but nothing outside that connection can see the rows until **commit**. Keep the two apart:
- **Flush mid-transaction** only for needs on the same connection: getting a database-generated ID, letting a later query in the same transaction see the row, or surfacing a constraint violation early.
- **Anything outside the transaction** (a queued job, a worker, another bounded context, a webhook receiver) cannot see uncommitted rows, and must not be told about them before commit.
  - With **conventional persistence**, record the durable publication intent in the transactional outbox in the same transaction as the state change; a relay publishes it after commit.
  - With **event-sourced persistence**, the committed authoritative event history can serve as the durable publication source. A feed consumer publishes events after they have committed, using its own checkpoint and delivery guarantees. Do not add a duplicate outbox entry for the same authoritative fact without a separate integration requirement.
  - A separate outbox can still be appropriate when an integration message has its own payload, lifecycle, or delivery contract rather than being a direct publication of the authoritative event.
- **Same-transaction in-process handlers** can react atomically inside the transaction when they share the same database and do no external I/O. They are not durable publication and do not make the fact visible outside the transaction. See [domain-events](../../domain-events/SKILL.md).
- **External calls** (payment gateway, third-party API) should not run inside the database transaction: they hold locks while waiting on the network and cannot be rolled back. Call them before the transaction with an idempotency key, or after commit through a reliable outbox- or event-feed-driven consumer.

If you write logic that assumes a row exists mid-flow for someone other than the current transaction, you have coupled business logic to ORM flush timing. Redesign around commit plus an appropriate durable publication mechanism—an outbox for conventional persistence or an authoritative event feed for event-sourced persistence—rather than flushing earlier.

## "I wanted a meaningful error if the insert failed"
You still get it. `flush()` throws; you catch at the boundary and return the error. The only difference from piecemeal inserts is *when* the error surfaces (at commit, not after each row). That is the correct trade for atomicity. If you need per-row failure semantics (e.g., "user saved but notification failed"), those are separate operations with separate boundaries — not one giant transaction.

## "Tracking callbacks for failures"
ORMs provide lifecycle hooks (`onFlush`, `postFlush`, Doctrine lifecycle callbacks/listeners; Eloquent model events; CakePHP/Yii `beforeSave`/`afterSave`). More importantly, **failure handling is an application concern**: wrap the commit in try/catch at the handler and react there. Don't bury recovery logic, transaction control, or domain-event dispatch in ORM callbacks, listeners, or model events.

## The Real Anti-Pattern
Hiding the DB behind ORM magic so that business logic is unknowingly coupled to end-of-request flush ordering. Fix by:
- Injecting repositories / persisting through explicit calls at known points.
- Keeping the domain **persistence-ignorant** — it never knows about flush timing (see [dependency-injection](../../dependency-injection/SKILL.md); persistence is infrastructure).
- Putting transaction boundaries in the application layer, not the ORM config.

## When the Row-Exists Requirement Is a Smell

If you constantly need "the row must exist right now so something else can read it," that is a signal to examine the transaction and publication boundary rather than flush piecemeal or commit early.

- With **conventional persistence**, use a transactional outbox: write the state change and the durable publication intent in the same transaction, then let a separate process publish after commit.
- With **event-sourced persistence**, use the committed authoritative event history as the durable publication source when its events satisfy the integration contract. A feed consumer publishes them with independent checkpoints and appropriate delivery guarantees.
- Use a separate outbox when an integration message has a distinct contract or lifecycle that warrants one.
- A same-transaction in-process handler can share the transaction for an atomic local reaction, but it is not a substitute for durable publication.

This preserves atomicity without coupling business logic to ORM flush timing. See [domain-events](../../domain-events/SKILL.md) and [event-sourcing](../../event-sourcing/SKILL.md).

## Related
- [orm-patterns.md](orm-patterns.md): Unit of Work framed as an ORM feature — selection and configuration, not reimplementation.
- [dependency-injection](../../dependency-injection/SKILL.md): persistence is infrastructure; the domain stays ignorant of flush timing.
- [domain-events](../../domain-events/SKILL.md): delivery-path choice between same-transaction in-process dispatch, best-effort post-commit handling, and durable publication through an outbox or authoritative event feed.
