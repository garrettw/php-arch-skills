---
name: distribution-patterns
description: Use this skill when designing remote interfaces or APIs, choosing coarse-grained operations, or shaping data that crosses a process or network boundary. Covers Remote Facade, DTOs, and HTTP/REST contracts. Triggers on REST/GraphQL/gRPC endpoint design, exposing use cases remotely, chatty APIs, leaking ORM entities, or translating across layers and contexts.
---

# Distribution Patterns

These are the patterns about communicating *across a boundary* (process, network, or layer). They address one root problem: **crossing a seam safely and cheaply without leaking the internals on either side.** Two patterns make up this skill:

- **Remote Facade** — the *operation contract* you expose to callers (coarse-grained, consumer-shaped).
- **DTO (Data Transfer Object)** — the *data shape* that travels across the seam.

Remote Facade is most often the **external**-facing contract (a REST endpoint, GraphQL mutation, gRPC method, command endpoint, message handler). A DTO is the **data shape** used both at that external boundary *and* at internal seams (between the application layer and the presentation layer, or across bounded contexts). The distinction is operation vs data, not strictly external vs internal — but the motivation in both cases is the same: don't drag the internal object model across the wire.

## Remote Facade

A Remote Facade is a coarse-grained facade over a web of fine-grained objects, applied specifically to make remote calls cheap. See [remote-facade.md](references/remote-facade.md) for the full definition, rules, tradeoff, and examples. Key constraints: the facade holds **no domain logic** and is the *only* remote surface (the objects beneath it are in-process with no remote interface), and the contract is shaped around **consumer needs**, not the object model.

## DTO (Data Transfer Object)

A DTO is a simple structure for moving data across a boundary — deliberately *not* a domain object. It keeps the API contract independent from the persistence/domain model so each can evolve for its own reasons. See [dto.md](references/dto.md) for the full treatment, why domain objects don't belong on the wire, and the command/query angle (Commands/Queries/Responses/Events are explicit DTOs).

## HTTP/REST contract

When a Remote Facade is exposed as a REST/HTTP interface, it also takes on a concrete contract beyond its operation shape — resource naming, method semantics, status codes, a consistent error envelope, pagination/versioning conventions, and transport security. Those HTTP-level details live in [http-api-contract.md](references/http-api-contract.md). The facade still holds no domain logic; the contract is about *how the surface speaks HTTP* so clients integrate predictably.

For authentication, authorization, tenant isolation, and sensitive-data handling across HTTP, queue, and infrastructure boundaries, see [security-architecture](../security-architecture/SKILL.md). The HTTP reference covers transport-level API practices, not the full authorization model.

## Boundaries

### Always Do
- Design the remote contract around **consumer needs**, not the internal object model.
- Make remote operations **coarse-grained** — one call carries everything the consumer needs.
- The Remote Facade holds **no domain logic** and is the *only* remote surface; the objects beneath it are in-process and have no remote interface.
- Carry data across the boundary as a **DTO**, not a domain object or ORM entity — the API contract and the domain model change for different reasons and should be separated.
- Treat DTOs as part of the **public contract**: give them validation, explicit serialization, and versioning as needed.

### Ask First
- Ask whether the call is genuinely **remote / cross-process**. In-process calls do not need a Remote Facade — adding one there is unnecessary indirection.
- Before introducing a DTO for an **in-process** seam, ask whether the two sides change for different reasons or speak different languages. If it's the same bounded context and ubiquitous language, reuse the existing layer object (domain object from a Repository, read model, value object) instead of duplicating it into a DTO — see [dto.md](references/dto.md).

### Never Do
- Never expose your entire object model remotely (`getCustomer()`, `getOrders()`, `getAddresses()`...). That is exactly what a Remote Facade exists to prevent.
- Never leak ORM entities, domain objects, lazy-loading proxies, or persistence state across the boundary — send a DTO instead.
- Never make many fine-grained remote calls where a single coarse-grained operation would do.

## Boundary Protection (the bigger picture)
Remote Facade and DTO are two members of a family of patterns whose job is to **protect a boundary** so internals don't leak across a seam. The same theme runs through Gateway (infrastructure), Mapper (model), Plugin (framework/extension), and Special Case (behavioral). See [boundary-protection-patterns.md](references/boundary-protection-patterns.md) for how these map onto Ports & Adapters / Hexagonal architecture — they are its intellectual foundation, not a rival to it.

## Reference Usage

| Task | Reference |
|---|---|
| Understand Remote Facade rules, tradeoffs, and examples | [remote-facade.md](references/remote-facade.md) |
| Shape boundary data with DTOs and understand why domain objects stay off the wire | [dto.md](references/dto.md) |
| Define HTTP/REST resource naming, status codes, errors, and pagination | [http-api-contract.md](references/http-api-contract.md) |
| See how boundary-protection patterns map onto Ports & Adapters | [boundary-protection-patterns.md](references/boundary-protection-patterns.md) |

## Related Skills
- [application-layer](../application-layer/SKILL.md): a command and its handler are the in-process expression of a use case; a Remote Facade is its remote-facing expression.
- [infrastructure-boundaries](../infrastructure-boundaries/SKILL.md): that skill is about *consuming* external systems behind adapters; this one is about *exposing* your own remote interface. It also covers Gateway and Mapper — two more boundary-protection patterns.
- [bounded-contexts](../bounded-contexts/SKILL.md): DTOs are the common currency when translating between contexts.
- [dependency-injection](../dependency-injection/SKILL.md): its Plugin pattern is the framework/extension boundary; Hexagonal "Adapter" is the generalization of these patterns.
- [php-domain-modeling](../php-domain-modeling/SKILL.md): its Special Case pattern protects the behavioral boundary (no more `null` checks across the domain seam).
- [php-domain-modeling/references/clean-code-foundations.md](../php-domain-modeling/references/clean-code-foundations.md): input validation at the boundary and Fail Fast are what the API contract's validation and error rules operationalize.
