---
name: bounded-contexts
description: Use this skill when designing system boundaries, discovering or defining bounded contexts, deciding where code belongs, or defining shared kernel and context map relationships in a PHP monolith.
---

# Bounded Context Design for PHP Monoliths

## When to Use Bounded Contexts (and When NOT to)
Bounded contexts are appropriate for complex applications with multiple business capabilities. They are not needed for every project.

| Use Bounded Contexts For                           | Do Not Use For                        |
|----------------------------------------------------|---------------------------------------|
| Complex business domain with multiple capabilities | Simple CRUD apps with one clear model |
| Distinct languages or lifecycles in one system     | One model with one vocabulary         |
| Long-lived system requiring clear ownership        | Prototypes, throwaway code            |
| Application with multiple integration surfaces     | Libraries, packages, SDKs             |

For libraries and packages, use standard PSR-4 namespacing to organize code. A package can contain one context's domain model without needing strategic context machinery. Bounded-context separation applies when the project has multiple domain capabilities with their own language and lifecycle, whether one developer or several teams own them. Team structure is useful evidence of where a boundary lies (Conway’s law), but it does not create or remove one. A small team mainly changes how formally the boundaries are documented and enforced, not whether they exist.

## System Overview
The backend north star for modular PHP applications is **business-capability-first bounded contexts**. Current folders, namespaces, controllers, database prefixes, and API route groups are supporting evidence, not the source of truth for ownership. This skill helps map out business boundaries and clarify cross-context integration patterns.

## Contexts, Subdomains, and Boundaries

- **Subdomain** — a problem-space area of the business (e.g., billing, fulfillment). One subdomain can be served by more than one bounded context when policies, language, lifecycles, or ownership genuinely diverge.
- **Bounded context** — a solution-space boundary within which one model and ubiquitous language remain internally consistent.
- **Module / package** — code organization inside a context, or a context packaged as a module; a folder or namespace is not proof of a boundary by itself.
- **Service / deployment** — a runtime/network boundary. A context can be a module in a monolith, and one monolith can contain many contexts. Extract a service only for concrete deployment, scaling, ownership, or failure-isolation needs.
- **Adapter / channel / vendor system** — an integration surface or infrastructure concern, not a bounded context.

## Numbered Workflows

### 1. Discovering Bounded Contexts
If evaluating whether a grouping of code should be a bounded context:
1. **Identify the Capability.** Does this grouping represent a distinct business capability, process, or lifecycle? If yes, it is a candidate.
2. **Apply the "Not a Bounded Context" Classifier.** If the grouping is primarily an infrastructure service (e.g., Search Engine), third-party integration (e.g., Salesforce), API surface, delivery channel (e.g., Email), or config mechanism, then it is **not** a bounded context.
3. **Assign Ownership.** Map the underlying business concepts to their true domain contexts (e.g., a payment webhook belongs to Billing, not a "Webhook" context).
4. **Check for additional boundary signals.** Look for genuinely different language, policies, lifecycles, rate of change, or ownership. One subdomain may legitimately have multiple contexts when those diverge. EventStorming or process mapping with business participants can help discover candidates; treat workshop output as hypotheses, not automatic truth. Do not split for folder tidiness, speculative scaling, or one-context-per-subdomain dogma.

### 2. Defining Cross-Context Ownership and Integration
If passing data between contexts:
1. **Identify the Source Fact.** The context that originates the fact (e.g., `Billing` for payments) remains the owner.
2. **Choose the Relationship.** Decide whether the contexts need close partnership, a small shared kernel, customer–supplier, conformist, an anti-corruption layer, or separate ways (see Context Relationship Patterns below). Prefer lower coupling when the integration value is low.
3. **Project the Fact, not Ownership.** If another context needs the fact (e.g., `Entitlements` needs to know if a user paid), it consumes a published API/contract or integration event without taking ownership of the source data.
4. **Choose the Mechanism.**
   - Same context / local transaction → direct call, domain service, or in-process domain event.
   - Cross-context with an immediate answer in the same process → published API/port plus ACL/DTO translation; never read another context's tables or repositories.
   - Cross-context eventual reaction → versioned integration contract via an outbox or the authoritative event feed; the consumer translates it to a local command and handles duplicates idempotently.
   - Low integration value → Separate Ways.
   Use `domain-events` for dispatch/transaction semantics, `reliable-messaging` for outbox/retries/idempotency, and `distribution-patterns` for remote API contracts.

### 3. Designing the Shared Kernel and Published Contracts
If extracting code to share across multiple contexts:
1. **Evaluate Necessity.** Share a concept only once a second context needs it. Until then it stays in its owning context's `Domain/`.
2. **Shared Kernel is for small jointly-owned model code.** If it is an identity reference (`UserId`) or a stable value type with no context-specific rules (`Money`, `DateRange`), place it in the Shared Kernel. Every context that uses it owns it jointly, so changes need their agreement; keep the set small, and prefer a well-known library (e.g., `brick/money`) when one fits.
3. **If its meaning or rules differ between contexts** (`Address`, `Price`, `Customer`), do not share it. Each context models its own version and translates at the boundary; tax, discounting, and context-specific rounding stay in the context that has them.
4. **Published integration contracts are Published Language, not Shared Kernel model code.** Put versioned contracts in a dedicated `Contracts` / published-language namespace owned by the publishing context. Change them by version, not by mutating a jointly-owned kernel; consumers depend on the contract, not on source domain classes.
5. **Keep event contracts plain.** Published contracts carry primitive values (`amountMinor: int`, `currency: string`), not Shared Kernel value objects, so consumers and the message format do not depend on PHP classes.
6. **If it is generic utility code** (e.g., array helpers), do not place it in the Shared Kernel.

## Context Relationship Patterns

Use these only when more than one context exists and their integration matters; the relationship can differ per pair.

| Pattern | Fits when | Watch |
|---|---|---|
| **Partnership** | Two contexts or teams with tightly coupled delivery coordinate and evolve interfaces together | Requires mutual commitment and synchronized releases |
| **Shared Kernel** | A small jointly-owned model/IDs/value types with joint change agreement | Keep tiny; never a utility dump or published contracts |
| **Customer–Supplier** | Upstream supplies what downstream needs, and downstream can influence priorities | Needs clear ownership and negotiation |
| **Conformist** | Downstream adopts the upstream model without translation | Couples downstream to upstream changes; use only when translation is not worth it |
| **Anti-Corruption Layer (ACL)** | Downstream must protect its language and invariants from an upstream, legacy, or external model | Not a generic DTO layer; keep it at the boundary and test the translation |
| **Open Host Service + Published Language** | Upstream exposes a stable contract/API to multiple consumers | Version and own the contract; never expose internal domain classes |
| **Separate Ways** | Integration value is low, or a local duplicate is cheaper than coupling | Valid choice; document why integration is omitted |

An ACL translates meaning, not just shapes. Place it between contexts or between a context and a legacy/external system, and keep adapter mechanics in `distribution-patterns` / `infrastructure-boundaries`.

## Recognizing Boundary Problems in an Existing Codebase

When analyzing an established codebase, these are signals of misplaced or missing boundaries (judge against real business capabilities; do not reshuffle folders for tidiness):

- **"Infrastructure" contexts.** A context named after a transport or vendor — `Webhooks`, `Email`, `Salesforce` — instead of a business capability. Webhooks/integrations are infrastructure, not contexts; re-home them to the capability that owns the fact (e.g., a payment webhook belongs to Billing).
- **Shared Kernel as a util dump.** The "common" namespace holds array helpers, base classes, and generic traits rather than a small set of identity references and stable shared value types. Published integration contracts do not belong here either; they are a Published Language owned by the publishing context.
- **Shared database tables or direct cross-context access.** A shared database server or schema is normal in a modular monolith, but each context must own its tables and data. Directly querying or writing another context's tables is hidden coupling; integrate through a contract, API, or event instead.
- **Missing translation at an upstream boundary.** Upstream or legacy models leak into downstream code without an ACL/conformist decision, so downstream language and invariants drift.
- **Structure-by-layer, not by-capability.** Code is sliced by technical layer (`Controllers/`, `Models/`, `Repositories/`) across the whole app rather than grouped by business capability, so a single feature's logic is scattered. The canonical context-first layout is in [directory-structure-templates.md](../application-layer/references/directory-structure-templates.md).
- **Hidden ownership.** No context map or glossary; the same term means different things in different areas, or facts are owned by the consumer rather than their source.
- **Circular dependencies between contexts.** Two contexts import each other to get a job done. Break the cycle with a port, an event, or by moving the shared concept into a Shared Kernel or down into the domain. Cyclic context coupling is a core *design debt* smell.
- **Shotgun surgery.** One business change forces edits across many contexts because a single responsibility is scattered. Consolidate that responsibility into the context that owns the capability (this is Separation of Concerns at the context scale).
- **Premature or dogmatic context extraction.** A context carved out "in case we need to scale later" before the capability exists. Don't split until there is a real, distinct business capability and a real owner (YAGNI at the architecture scale); conversely, don't force every subdomain into exactly one context when language/policy/lifecycle genuinely diverges.

## Boundaries

### Always Do
- Always use the [Context Map Template](references/context-map-template.md) to document how contexts interact.
- Always give each context its own top-level folder with its own layers, following the [directory structure templates](../application-layer/references/directory-structure-templates.md).
- Always establish clear ownership for terms using the [Glossary Template](references/glossary-template.md).
- Always treat the context map as a living document; revisit boundaries when language, policy, lifecycle, ownership, or rate of change diverges. Split or merge incrementally and update map, glossary, and contracts together (see `architecture-migration`).

### Ask First
- Ask before introducing a new bounded context; ensure it aligns with a distinct business capability.

### Never Do
- Never mix infrastructure boundaries (like third-party APIs) with domain boundaries.
- Never turn the Shared Kernel into a generic "utilities dump" or "common bucket".
- Never place published integration contracts in the Shared Kernel; use a versioned Published Language/`Contracts` namespace owned by the publishing context.
- Never let one context read or write another context's tables or repositories directly; own the data and integrate through a contract, API, or event.
- Never skim DDD as just a directory structure. Bounded contexts are defined by a ubiquitous language and business capability, not by folders or namespaces.

## Reference Usage

| Task | Reference |
|---|---|
| Document contexts and their relationships | [context-map-template.md](references/context-map-template.md) |
| Record ubiquitous-language terms and ownership | [glossary-template.md](references/glossary-template.md) |
| Use the canonical context-first directory layout | [directory-structure-templates.md](../application-layer/references/directory-structure-templates.md) |

## Related Skills
- [application-layer](../application-layer/SKILL.md): use-case handlers and the canonical context directory layout.
- [domain-events](../domain-events/SKILL.md): delivery timing and versioned integration contracts between contexts.
- [reliable-messaging](../reliable-messaging/SKILL.md): outbox/retry/idempotency mechanics for cross-context asynchronous integration.
- [distribution-patterns](../distribution-patterns/SKILL.md): remote API contracts and DTO translation at context boundaries.
- [architecture-migration](../architecture-migration/SKILL.md): split or merge contexts incrementally within a touched area.
