# Context Map Template

This template helps you define the bounded contexts for your application using business capabilities as the primary split.

## Contexts

*(List each bounded context and briefly describe the business facts, lifecycles, and policies it owns.)*

- **[Context Name 1]** — [List of core concepts, e.g., billing address, payment methods, checkout options]
- **[Context Name 2]** — [List of core concepts, e.g., product catalog, asset visibility, search recommendations]
- **[Context Name 3]** — [List of core concepts, e.g., user identity, authentication, session lifecycle, roles]

## Target PHP Path Segments

Use these paths for new or meaningfully refactored code. The canonical context name remains the business-language name above; the path segment is only the filesystem/namespace segment. Each context owns its own `Domain`, `Application`, `Infrastructure`, and `Interface` folders (see [directory-structure-templates.md](../../application-layer/references/directory-structure-templates.md)).

| Bounded Context   | Path                                                            |
|-------------------|-----------------------------------------------------------------|
| [Context Name 1]  | `src/[PathSegment1]/{Domain,Application,Infrastructure,Interface}/` |
| [Context Name 2]  | `src/[PathSegment2]/{Domain,Application,Infrastructure,Interface}/` |

## Relationships

*(Document each pair that actually integrates, using a pattern from `SKILL.md` where it helps. Relationships can differ per pair.)*

- **[Context 1] → [Context 2]**: [Relationship pattern, e.g., Customer–Supplier, Shared Kernel, Conformist, ACL, Open Host Service / Published Language, Partnership, Separate Ways] — [What fact or capability flows, direction, and why this relationship fits]
  - **Owner / contract:** [Who owns the source fact and the published contract/API]
  - **Mechanism:** [Direct call / in-process domain event / synchronous API with ACL / integration event via outbox or event feed / shared kernel / separate ways]
  - **Consistency & latency:** [Immediate/same transaction, read-your-writes, or eventual; what delay/failure is acceptable]
  - **Translation / ACL:** [Where translation happens and what it protects downstream from]
  - **Versioning:** [Contract/API versioning and compatibility policy]
- **[Context A] → [Context B]**: [Repeat as needed]

## Shared Kernel Candidates (Cross-Context Concepts)

*(List only the minimal, jointly-owned model concepts. Keep this set small; published integration contracts belong below, not here.)*

- `[IdentityReferenceId]` identity references
- `[ValueObject]` stable value type with no context-specific rules, needed by more than one context (e.g., Money, DateRange)

## Published Contracts (Published Language)

*(List versioned integration contracts owned by the publishing context. These live in a `Contracts` / published-language namespace, carry primitive values, and are not Shared Kernel model code.)*

- **[Publishing Context] → [Contract / API name]**: [What fact it publishes, versioning policy, and link to schema/contract definition]

## Boundary Clarifications

*(List specific, nuanced decisions about what belongs where, especially for concepts that could easily be misplaced)*

- [Clarification 1, e.g., SSO login flows belong to Identity, but Enterprise SSO settings belong to Account Management]
- [Clarification 2, e.g., Integration X is a third-party boundary, not a bounded context]

## Data Ownership

*(State where each context stores its own data and how others may access it. A shared database server/schema is fine in a monolith if tables are owned; direct cross-context table access is not.)*

- **[Context]**: owns [tables/aggregates]; others integrate via [API/contract/event], never by querying these tables directly.

## Revisit Triggers

*(List specific future scenarios that would warrant reconsidering these boundaries)*

- Reconsider **[Potential New Context]** if the app starts owning [specific new capability or lifecycle].
- Reconsider splitting **[Current Context]** if [specific sub-areas] develop distinct language, policies, workflows, ownership, or rate of change.
- Reconsider merging contexts if [their models/policies] stay identical and coordination cost outweighs separation.
