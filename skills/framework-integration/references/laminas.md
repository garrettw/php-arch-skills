# Laminas

Laminas is the community-driven continuation of Zend Framework. It is used in enterprise and legacy-migration contexts.

- **Components over framework.** Laminas is a component library first. Use individual components (DI, DB, EventManager) rather than the full MVC stack when building clean architecture.
- **Better DI than ZF2.** `laminas/laminas-di` and `laminas/laminas-servicemanager` support constructor injection and configuration-driven wiring. Register ports and bind adapters in module or global config.
- **TableGateway is still the persistence pattern.** `Laminas\Db\TableGateway\TableGateway` is a driven adapter. Wrap it in a repository interface.
- **EventManager.** It is in-process: use it for same-transaction handlers that share the database transaction and do no external I/O, or for best-effort reactions inside one context. For durable publication or cross-context communication, use a transactional outbox with conventional persistence, or a durable event-store feed with event-sourced persistence. A separate outbox is appropriate when an integration message has its own contract or lifecycle. Do not let listeners grow into God classes (see `domain-events`, `reliable-messaging`, and `event-sourcing`).
- **Migration from ZF2.** If migrating from Zend Framework 2, start by replacing `Zend\*` namespaces with `Laminas\*` and then introduce proper DI.
