---
name: php-domain-modeling
description: Use this skill when deciding whether to use rich domain objects vs lean ORM entities, choosing Transaction Script vs Table Module vs a Domain Model, identifying real business objects, or evaluating the cost-benefit of full DDD vs lean structure in a PHP application.
---

# Domain Modeling for PHP Apps

## When to Use (and When NOT to)
DDD adds ceremony that must justify its cost. Use DDD when the domain is complex — many rules, invariants, and state transitions — and the system will be maintained for years. Skip DDD for throwaway prototypes and for simple CRUD with few business rules. **When the signals below disagree, complexity and lifespan decide;** the others only adjust how much ceremony is worth it.

| Use DDD For                                    | Use Simpler Patterns For                     |
|------------------------------------------------|----------------------------------------------|
| Complex business domain with many invariants   | Simple CRUD, few business rules              |
| Long-lived system, including its first release | Throwaway prototype or spike                 |
| Multiple entry points (API, CLI, events)       | Single entry point, simple API               |
| Need to swap infrastructure (DB, broker)       | Fixed infrastructure, unlikely to change     |
| High test coverage required                    | Quick scripts, internal tools                |

Team size is not a reason to skip DDD in a complex domain: a solo developer — especially one working with AI agents — benefits from explicit rules and boundaries as much as a team does. It does change how much enforcement and formality pay off (see `bounded-contexts`).

**Start simple. Evolve complexity only when needed.** Most systems do not need full DDD. For libraries, packages, or SDKs that have no user-facing behavior, plain PSR-4 classes with clear names are usually sufficient. For simple CRUD, lean ORM entities are preferable to rich domain objects.

Note: the choices below (Transaction Script, Table Module, Domain Model) are about *how business rules are organized*. The **Application (or Service) Layer** sits **above** this spectrum — it defines the application's boundary and coordinates whichever domain-logic style you pick. See the `application-layer` skill for Service Layer definition and the overuse anti-pattern (`Controller → Service → Repository → Entity` with an anemic domain).

### You do not pick one style for the whole codebase
An application does **not** have to commit to a single domain-modeling style everywhere. Different areas of a system have different complexity, and the right pattern varies by area:

- A reporting/reporting-adjacent area may be best as a **Table Module** (set-oriented, data-centric).
- A simple admin or CRUD feature may be best as a **Transaction Script**.
- The core, rule-heavy part of the business (pricing, billing, entitlements) may warrant a rich **Domain Model**.

Choose the lightest pattern that fits *that area's* rules, and let each area evolve independently toward a heavier pattern as its rules demand. This is exactly the job of **bounded contexts** (see the `bounded-contexts` skill): a context is a natural boundary inside which one domain-logic style can be the default without forcing it on the rest of the system. Do not let a heavy pattern leak from a complex context into a simple one, and do not force a simple pattern onto a context that clearly needs rich behavior.

### Transaction Script: the simpler default
Before reaching for a rich Domain Model, consider a [Transaction Script](references/transaction-script.md). A Transaction Script is a single procedure per request that orchestrates the steps (validate → fetch → calculate → save) and talks to the database through a thin gateway. It is the lightest way to organize business logic and the right default for simple CRUD, linear request/response flows, and prototypes. Upgrade to a Domain Model only when the same rules start repeating across scripts and drifting out of sync.

### Table Module: the middle ground
When logic is shaped around *sets of rows in a table* rather than individual objects, a [Table Module](references/table-module.md) is the compromise between Transaction Script and a Domain Model. It is one class per table whose single instance operates over a recordset of all rows, bundling behavior with the data without paying the O/R-mapping cost of a Domain Model. Use it for table-centric logic (totals, summaries, batch updates, data-grid/report UIs). Move to a Domain Model only when rows need their own identity, relationships, or polymorphic behavior.

## System Overview
Use Domain-Driven Design (DDD) to make business rules explicit, not to add ceremony. Every backend abstraction should justify itself by reducing complexity, protecting an invariant, improving locality, or making tests clearer. This skill guides the decision process for introducing rich domain objects and structuring business operations.

## Numbered Workflows

### 1. Identifying the Real Business Object
If the user asks to model a new noun or entity:
1. **Challenge the initial noun.** Ask if the core concept is actually an operation, lifecycle, policy, or transaction that keeps several facts consistent.
2. **Reframe around events.** Instead of asking "Can this user do X?", ask "Can this operation happen?"
3. **If the object is just a data shell**, do not give it domain rules. See step 2.

### 2. Choosing Transaction Script vs a Rich Domain Model
If you are deciding how to organize a feature's business logic:
1. **Prefer Transaction Script by default.** If the feature is a linear, single-path procedure (read some data, validate, write a result) with few or no business rules, implement it as a Transaction Script (one procedure per request, thin DB gateway). Do not introduce a rich domain object.
2. **Watch for duplication.** If the same validation, calculation, or policy already appears in more than one script (or is about to), that behavior belongs on a shared domain object, not copied across scripts. Upgrade then.
3. **Consider a Table Module for row-set logic.** If the feature computes over many rows of one table (totals, summaries, batch updates) or backs a data-grid/report UI, use a Table Module: one class per table operating on a recordset, paired with a thin gateway. Move to a Domain Model once the rules become individualized per row (per-customer pricing, tax exemptions, regional rules, contract terms, subscriptions).
4. **Otherwise evaluate Domain Behavior.** Does the feature have meaningful invariants, business rules, state transitions, or cross-context policy that need object identity and relationships?
5. **Evaluate Testability.** Would the core rule be easier to test in-memory without booting the framework or database?
6. **If Yes to either 4 or 5:** Propose building a rich domain object. Decide persistence separately: a rich ORM-mapped entity is often sufficient if its invariants can be exercised in plain PHP without booting the framework or database. With a Data Mapper ORM such as Doctrine or Cycle ORM, mapping attributes or metadata alone do not prevent this; runtime behavior (lazy loading, lifecycle callbacks, UnitOfWork) is what matters. Active Record ORMs (Eloquent, CakePHP, Yii) tie behavior to a persistence base class, so test the rule without the model base class before relying on one as an aggregate. Introduce a separate domain model with mappers/repositories only when the domain representation must diverge from the schema or ORM runtime behavior compromises invariants or testability. Do not create two 1:1 synchronized entity layers without a concrete reason (see `persistence-patterns`).
7. **If No to both:** Propose using lean ORM entities directly. Do not build a separate pure PHP domain object.

### 3. Structuring Services and Handlers
If you are writing an application service or handler:
1. **Load data:** Retrieve required state from repositories or adapters.
2. **Decide:** Pass the data to a rich domain object to make the business decision.
3. **Persist:** Save the result via the repository.
4. **Use a domain service sparingly.** Add a domain service only for a stateless domain rule that spans concepts and belongs on no single entity or value object. Loading, transaction control, and use-case coordination belong in the application service.

### 4. Defining Aggregate Boundaries
If deciding whether related entities belong in the same aggregate:
1. **Transaction Consistency.** Must they be consistent together in a single transaction? If yes, place them in the same aggregate.
2. **Reference other aggregates by ID only.** Inside an aggregate, objects may hold direct references to each other. Across aggregates, hold only the other root's ID. If one entity seems to need a direct object reference to another, either they belong in the same aggregate or the reference should become an ID.
3. **Keep aggregates small.** If loading an aggregate pulls in many entities to protect only a few invariants, or concurrent users keep conflicting on it, split it into smaller aggregates and use durable events or processes for eventual consistency when intermediate states are acceptable.
4. **Rule of thumb:** Prefer one aggregate changed per transaction; size aggregates around the invariants they protect. A single local database transaction may deliberately change more than one aggregate when a business invariant genuinely requires immediate atomicity and the storage supports it; document why and check whether an aggregate boundary is actually wrong. When eventual consistency is acceptable, use durable events/processes with explicit failure handling. Never assume atomicity across independent databases or stores; cross-store invariants need an explicit consistency mechanism (see `event-sourcing/references/command-context-consistency.md`).

### 5. Modeling Exceptional-but-Valid States
If a query or method might return "nothing" or a degenerate state (`null` customer, empty cart, no discount):
1. **Prefer a Special Case over `null`.** Return an object implementing the same interface as the real one — `GuestUser`, `AnonymousCustomer`, `EmptyCart`, `NoDiscount` — so callers skip the `if ($x !== null)` ceremony (see [special-case.md](references/special-case.md)).
2. **Name the state, don't hide absence.** `NoDiscount` is a real, named business state; model it as a first-class object, not a missing value.
3. **Don't hide errors.** Only use a Special Case for a *valid* domain outcome. If the situation is a failure (lookup failed, invariant broken, timeout), surface it as an exception or error result — never mask it behind a Special Case.
- **Bigger picture:** Special Case protects the *behavioral* boundary — one of a family of boundary-protection patterns (with Gateway, Mapper, Remote Facade, DTO, Plugin) that underlie Hexagonal architecture. See [boundary-protection-patterns.md](../distribution-patterns/references/boundary-protection-patterns.md).

## Recognizing Problems in an Existing Model

When analyzing an established codebase, these are the domain-modeling smells to look for. Each is a *signal*, not an automatic defect — judge it against the area's real complexity before recommending change:

- **Anemic domain with logic in services.** Entities are data shells; all rules live in `Service → Repository → Entity` flows. Migrate the rules down only when you next touch that area (see the `architecture-migration` skill's trigger rule — never refactor untouched code for tidiness).
- **Business logic in ORM callbacks / model events.** Rules fire inside `saving`, `created`, or entity lifecycle hooks, where they can't be tested without the framework and bypass the application layer's transaction/side-effect control.
- **`null` returned for a valid absence.** A missing customer, empty cart, or no discount is modeled as `null`, forcing `if ($x !== null)` at every call site. Replace with a Special Case object.
- **Wrong pattern for the area's complexity.** A rich Domain Model forced onto simple CRUD (ceremony without payoff), or a Transaction Script stretched far past its useful life (the same validation/rule duplicated across many scripts, drifting out of sync).
- **Repository per entity.** One repo per entity instead of per aggregate root, which lets callers bypass aggregate consistency boundaries.
- **Concerns tangled in one object.** An entity or handler that parses the request, validates, runs rules, writes SQL, and sends mail (SRP / Separation of Concerns). Split responsibilities into entity + repository + handler.
- **Reaching through object chains.** `$a->getB()->getC()->doSomething()` across aggregates or value objects (Law of Demeter) — ask the owning object to do the work instead.
- **Public state with no protection.** Entities with public/settable fields that let external code break an invariant instead of going through a method (Encapsulation).
- **Premature abstraction.** Interfaces, base classes, or strategy hierarchies with a single implementation and no second use case on the horizon (YAGNI) — see [clean-code-foundations.md](references/clean-code-foundations.md).
- **DDD ceremony without payoff.** A domain service that only loads/saves and coordinates (that is application-layer work), a factory or interface for a simple constructor, a value object for every scalar, or a domain event with no real consumer all add indirection without protecting an invariant.
- **ORM runtime leaking into decisions.** Invariants or rules that trigger lazy loading, dirty tracking, or callbacks, or that only pass when a database/session is booted. Keep domain decisions runnable with plain PHP; use ORM lifecycle callbacks or model events (Doctrine callbacks/listeners, Eloquent events) only for persistence mechanics.

## Boundaries

### Always Do
- Always evaluate whether the abstraction justifies its cost before introducing a mapper or domain interface.
- Always ensure rich domain objects can be tested with plain PHP, without booting the framework.
- Always read the [Decision Flowchart](references/decision-flowchart.md) before deciding on a structure.
- Always consider a [Transaction Script](references/transaction-script.md) before reaching for a rich Domain Model; it is the lighter default for simple, linear procedures.
- Always consider a [Table Module](references/table-module.md) when logic operates over sets of rows in a single table, before paying for a full Domain Model's O/R mapping.
- Always use "unique identity that persists" → Entity, "defined only by attributes" → Value Object when deciding between the two.
- Always model an exceptional-but-valid state as a Special Case object ([special-case.md](references/special-case.md)) instead of returning `null`, but never use a Special Case to mask a genuine error.
- Always name classes and methods for the responsibility or business capability they carry (`InvoiceCalculator`, `PaymentGateway`), and name values for what they *mean* (`invoice`, `pendingOrders`) rather than their type (`data`, `result`, `list`).
- Always use the context's ubiquitous language in code; record terms and ownership with the `bounded-contexts` glossary template.

### Ask First
- Ask before extracting intermediate Command classes, Request DTOs, or "domain services" unless they carry meaningful domain data.
- Ask before splitting a lean CRUD entity into a full DDD aggregate.

### Never Do
- Never hide a multi-step workflow behind a chain of cooperating services (e.g., Service A calls Service B calls Service C). Each application handler should own one complete business result; for genuinely multi-step coordination, use an explicit process manager or saga at the application layer (see `reliable-messaging`).
- Never place core business rules in framework controllers, ORM callbacks, or provider adapters.
- Never build a repository per entity. Use one repository per aggregate root to preserve consistency boundaries.

## Reference Usage

| Task | Reference |
|---|---|
| Choose between rich and lean persistence structures | [decision-flowchart.md](references/decision-flowchart.md) |
| Implement the simpler default for linear procedures | [transaction-script.md](references/transaction-script.md) |
| Implement row-set/table-centric logic | [table-module.md](references/table-module.md) |
| Model exceptional-but-valid states without `null` | [special-case.md](references/special-case.md) |
| Use Strategy, Builder, Composite, State, Visitor, or Observer in the domain | [behavioral-structural-patterns.md](references/behavioral-structural-patterns.md) |
| Apply the SOLID principles to PHP domain and application design | [solid-principles.md](references/solid-principles.md) |
| Review separation of concerns, fail fast, YAGNI, DRY, and other foundations | [clean-code-foundations.md](references/clean-code-foundations.md) |
| Avoid AI-generated code smells and generic slop | [code-taste.md](references/code-taste.md) |
| Use enums, Result, and traits idiomatically for the domain | [php-domain-idioms.md](references/php-domain-idioms.md) |

## Related Skills
- [bounded-contexts](../bounded-contexts/SKILL.md): which domain-logic style an area can default to.
- [persistence-patterns](../persistence-patterns/SKILL.md): mapper/repository choices after the modeling style is chosen.
- [application-layer](../application-layer/SKILL.md): use-case handlers and services above the domain.
- [architecture-migration](../architecture-migration/SKILL.md): evolve an existing model incrementally when a trigger appears.
- [event-sourcing](../event-sourcing/SKILL.md): authoritative event history as an alternative when historical facts justify it.
