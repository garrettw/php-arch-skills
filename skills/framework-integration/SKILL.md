---
name: framework-integration
description: Use this skill when applying clean-architecture, DDD, or hexagonal wiring inside a specific PHP framework (Laravel, Symfony, Slim, CakePHP, CodeIgniter, Yii, Laminas, Mezzio, Zend, legacy apps). Covers port-to-framework mapping, adapter placement, composition roots, and framework-specific pitfalls. Do not use it to choose a framework.
---

# Framework Integration for Clean Architecture & DDD

This skill assumes familiarity with the framework-agnostic skills (`php-domain-modeling`, `application-layer`, `infrastructure-boundaries`, etc.). It provides framework-specific mappings for ports, adapters, DI wiring, and common anti-patterns.

Note that not every feature needs full DDD wiring. The [`php-domain-modeling`](../php-domain-modeling/SKILL.md) skill defines lighter defaults — a **Transaction Script** (one procedure per request) or a **Table Module** (one class per table operating on a recordset) — for simple or data-centric features. This skill still applies to those patterns: keep the framework controller thin and delegate to the script/module, and keep the framework ORM in an adapter rather than treating it as the domain. Reach for the full DDD port/adapter wiring below only when the feature's rules justify it.

## When to Apply This Guidance
Use this skill when the project already decided which framework to use and needs to apply clean architecture patterns *within* that framework. Do not use it to choose a framework.

## Port-to-Framework Mapping

| Concept | Laravel | Symfony | Slim | CakePHP 3.x/4.x | CakePHP 5.x | CodeIgniter 4 | Yii 2 | Yii 3 | Laminas | Mezzio |
|---------|---------|---------|------|-----------------|-------------|---------------|-------|-------|--------|--------|
| Driver Entry | Route -> Controller -> Handler | Controller -> Handler | Route -> Callable -> Handler | Controller/Table -> Handler | Controller/Command -> Handler | Controller -> Handler | Controller -> Handler | Route -> Handler | Controller -> Handler | Middleware -> Handler |
| Repository Port | Interface in `[Context]/Domain` | Interface in `[Context]/Domain` | Interface in `[Context]/Domain` | Interface in `[Context]/Domain` | Interface in `[Context]/Domain` | Interface in `[Context]/Domain` | Interface in `[Context]/Domain` | Interface in `[Context]/Domain` | Interface in `[Context]/Domain` | Interface in `[Context]/Domain` |
| Repository Adapter | Eloquent in `[Context]/Infrastructure/Persistence` | Doctrine in `[Context]/Infrastructure/Persistence` | PDO/ORM in `[Context]/Infrastructure/Persistence` | Table in `[Context]/Infrastructure/Persistence` | Table in `[Context]/Infrastructure/Persistence` | Model in `[Context]/Infrastructure/Persistence` | ActiveRecord in `[Context]/Infrastructure/Persistence` | ActiveRecord, Cycle ORM, or another ORM in `[Context]/Infrastructure/Persistence` | TableGateway in `[Context]/Infrastructure/Persistence` | Laminas Db in `[Context]/Infrastructure/Persistence` |
| DI Composition Root | `AppServiceProvider` / `singleton()` | `services.yaml` / `config/services.php` | Custom factory or foreach bind | `src/Application.php` or `bootstrap.php` | `src/Application.php` or `bootstrap.php` | `app/Config/Services.php` | `config/web.php` / DI container | `config/common/di/*.php` | Module config + DI | `config/autoload/dependencies.global.php` |
| In-process Events (one context; see timing note) | Laravel Events | Symfony EventDispatcher | Any PSR-14 dispatcher (e.g., `league/event`) | CakePHP EventManager | CakePHP EventManager | `CodeIgniter\Events\Events` | Yii Event | PSR-14 dispatcher (`yiisoft/event-dispatcher`) | Laminas EventManager | Laminas EventManager |
| Reliable Publishing (outbox relay) | Relay command dispatching queued jobs | Relay publishing through Messenger | Relay worker + broker client | Relay shell/command + queue plugin | Relay command + `cakephp/queue` | Relay `spark` command + queue library | Relay console command + `yii2-queue` | Relay command + `yiisoft/queue` | Relay worker + broker client | Relay worker + broker client |

Repository Port rows apply where an area uses ports and adapters. Lean areas inject the concrete repository.

The in-process event row covers framework event dispatchers for same-context reactions. They can invoke same-transaction handlers only when the handlers share the database transaction and do no external I/O, or best-effort reactions after commit where losing an event is harmless.

For durable publication or cross-context communication, choose the persistence mechanism according to the source of truth:

- **Conventional persistence:** Write the state change and integration message to the transactional outbox in the same transaction. A relay publishes it after commit.
- **Event-sourced persistence:** Use a durable event feed with its own checkpoint and delivery guarantees to publish selected committed authoritative events. Translate or filter internal domain events into stable, versioned integration contracts where necessary; the feed is the durable publication source, not automatically the public contract. Use a separate outbox only when an integration message has a distinct contract or lifecycle that warrants one.

Never dispatch durable or cross-context events from the handler before commit or rely on framework in-process dispatch as the durability mechanism. See [domain-events](../domain-events/SKILL.md), [reliable-messaging](../reliable-messaging/SKILL.md), and [event-sourcing](../event-sourcing/SKILL.md).

## Boundaries

### Always Do
- Always keep framework-specific objects (Request, Eloquent Model, AR Entity, Table) in driver/driven adapters.
- Always register adapter-to-port bindings in a single composition root.
- Always write domain logic in plain PHP classes with zero framework dependencies.
- Always convert framework request/response objects to domain-neutral DTOs at the boundary.

### Ask First
- Ask before using a framework's built-in "magic" (Facades, Service Locators, Gii, Behaviors) in a new codebase. Is there a cleaner explicit alternative?
- Ask before deciding to fight the framework's conventions if the project is small and short-lived. Sometimes the convention is the right trade-off. For simple or data-centric features, prefer a [Transaction Script](../php-domain-modeling/references/transaction-script.md) or [Table Module](../php-domain-modeling/references/table-module.md) over either full DDD wiring or dumping logic in the controller.

### Never Do
- Never import framework base classes, facades, or static service locators into domain or application code.
- Never use framework-specific exceptions or response objects as return types from handlers.
- In an area with a rich domain model, never treat an Active Record model (Eloquent, CakePHP Table/Entity, Yii ActiveRecord) as your aggregate root; it is an adapter, not the domain. In lean CRUD areas, using the model directly is the intended choice (see `php-domain-modeling`). A Data Mapper ORM entity (Doctrine, etc.) may serve as the aggregate if its mapping stays outside the domain logic and its invariants live in its own methods. See [symfony.md](references/symfony.md).
- Never assume that "the framework does it" is a reason to skip clean-architecture boundaries in a complex, long-lived application.
- Never put business logic directly in a framework controller, even for lighter patterns. Delegate to a Transaction Script or Table Module and keep the controller as a thin adapter.

## Reference Usage

| Category | Framework | Reference File |
|----------|-----------|----------------|
| Modern   | Laravel   | [laravel.md](references/laravel.md) |
| Modern   | Symfony   | [symfony.md](references/symfony.md) |
| Modern   | Slim      | [slim.md](references/slim.md) |
| Modern   | CakePHP 5.x | [cakephp-5.md](references/cakephp-5.md) |
| Modern   | CodeIgniter 4 | [codeigniter-4.md](references/codeigniter-4.md) |
| Modern   | Yii 3     | [yii-3.md](references/yii-3.md) |
| Modern   | Laminas   | [laminas.md](references/laminas.md) |
| Modern   | Mezzio    | [mezzio.md](references/mezzio.md) |
| Legacy   | Zend Framework 1 | [zend-framework-1.md](references/zend-framework-1.md) |
| Legacy   | Zend Framework 2 | [zend-framework-2.md](references/zend-framework-2.md) |
| Legacy   | CakePHP 2.x | [cakephp-2.md](references/cakephp-2.md) |
| Legacy   | CakePHP 3.x/4.x | [cakephp-3-4.md](references/cakephp-3-4.md) |
| Legacy   | Yii 1.1   | [yii-1.md](references/yii-1.md) |
| Legacy   | Yii 2     | [yii-2.md](references/yii-2.md) |
| Legacy   | CodeIgniter 3 | [codeigniter-3.md](references/codeigniter-3.md) |

Read the relevant reference file for framework-specific anti-patterns and guidance. The mapping table above applies across all frameworks.

## Related Skills
- [action-domain-responder](../action-domain-responder/SKILL.md): how the framework controller maps onto Action-Domain-Responder and how to extract a true Responder.
- [action-domain-responder-by-framework.md](../action-domain-responder/references/action-domain-responder-by-framework.md): per-framework steps toward a proper Responder split.
- [application-layer](../application-layer/SKILL.md): handler orchestration and transaction boundaries.
- [infrastructure-boundaries](../infrastructure-boundaries/SKILL.md): port/adapter design behind the framework edge.
- [dependency-injection](../dependency-injection/SKILL.md): composition-root wiring and port naming.
