# Sources for PHP Architecture Skills

A working directory of influential authors, practitioners, standards bodies, framework maintainers, and primary documentation relevant to this repository.

This is a **research index, not an endorsement list**. Inclusion means a source may offer useful foundations, implementation experience, criticism, or authoritative technical documentation. It does not mean every recommendation from that source should be adopted. Evaluate each source against its context, assumptions, date, and the repository's existing guidance.

## How to use this catalog

- Prefer original articles, papers, talks, books, specifications, and official documentation over summaries.
- Distinguish foundational work from current implementation guidance.
- Record disagreements and limitations, not just supporting arguments.
- Link a source to the specific skill and decision it can inform.
- Verify that a page is still available and technically current before relying on it.

## Domain-driven design, domain modeling, bounded contexts, and domain events

| Person / organization | Relevance | Where to find their work |
|---|---|---|
| **Eric Evans** | Foundational Domain-Driven Design (DDD): ubiquitous language, strategic design, bounded contexts, aggregates, and modeling. | [Domain Language](https://www.domainlanguage.com/ddd/) and *Domain-Driven Design: Tackling Complexity in the Heart of Software*. |
| **Vaughn Vernon** | Practical DDD, aggregate design, context mapping, and applying DDD in software systems. | [Vaughn Vernon's site](https://www.vaughnvernon.com/) and *Implementing Domain-Driven Design*. |
| **Udi Dahan** | Domain model encapsulation, domain events, service boundaries, and distributed business processes. | [Udi Dahan's blog](https://udidahan.com/). |
| **Jimmy Bogard** | Practical domain-event patterns, application architecture, and implementation trade-offs. | [Lostechies — A better domain events pattern](https://lostechies.com/jimmybogard/2014/05/13/a-better-domain-events-pattern/). |
| **Cesar de la Torre** | Domain events and integration events, particularly in microservice architectures and .NET systems. | [Microsoft DevBlogs](https://devblogs.microsoft.com/cesardelatorre/) and Microsoft's [domain events design and implementation guidance](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/domain-events-design-implementation). |
| **Alberto Brandolini** | EventStorming, collaborative domain discovery, and modeling complex business domains. | [EventStorming](https://www.eventstorming.com/). |
| **Martin Fowler** | Enterprise application patterns, domain logic, refactoring, event-driven architecture, and architectural trade-offs. | [Martin Fowler's site](https://martinfowler.com/), especially the [EAA Catalog](https://martinfowler.com/eaaCatalog/). |
| **Matthias Noback** | PHP-specific domain modeling, layers, ports and adapters, application services, and pragmatic architecture. | [Matthias Noback's articles](https://matthiasnoback.nl/posts/). |
| **Mark Seemann** | Functional programming, dependency injection, composition roots, and modeling application behavior. | [ploeh blog](https://blog.ploeh.dk/). |

## Event sourcing, CQRS, and event-driven design

| Person / organization | Relevance | Where to find their work |
|---|---|---|
| **Greg Young** | Foundational CQRS and event-sourcing concepts, stream-oriented persistence, and consistency. | [Greg Young's blog](https://gregoryyoung.wordpress.com/). |
| **Rico Fritzsche** | Event-oriented design, arguments for considering event sourcing by default, simple event-sourcing implementations, and dual-write concerns. | [Rico Fritzsche's articles](https://ricofritzsche.me/). |
| **Oskar Dudycz** | Practical event sourcing, event stores, projections, subscriptions, checkpoints, schema evolution, and operational trade-offs. | [Event-Driven.io](https://event-driven.io/en/). |
| **Vaughn Vernon** | Event-sourced aggregates and the relationship between DDD and event-sourced systems. | [Vaughn Vernon's site](https://www.vaughnvernon.com/). |
| **Udi Dahan** | Domain events, service boundaries, messaging, and distributed business processes. | [Udi Dahan's blog](https://udidahan.com/). |
| **Kurrent / EventStore community** | Event-store implementation, stream concurrency, subscriptions, projections, and operational behavior. Treat product documentation as implementation-specific rather than universal architecture doctrine. | [Kurrent documentation](https://docs.kurrent.io/). |
| **Kelsey Hightower** | An adjacent operational voice rather than an event-sourcing authority; useful for simplicity, operational discipline, and avoiding unnecessary infrastructure. | [Kelsey Hightower's site](https://www.kelseyhightower.com/). |

## System architecture, distributed systems, and integration

| Person / organization | Relevance | Where to find their work |
|---|---|---|
| **Sam Newman** | Microservices, monolith decomposition, distributed systems, and incremental migration. | [Sam Newman's writing](https://samnewman.io/writing/). |
| **Neal Ford** | Evolutionary architecture, fitness functions, architecture trade-offs, and technical decision-making. | [Neal Ford's site](https://nealford.com/). |
| **Mark Richards** | Architecture styles, system design, distributed architecture, and architecture trade-offs. | [Developer to Architect](https://www.developertoarchitect.com/). |
| **Simon Brown** | Software architecture communication, architecture diagrams, and the C4 model. | [C4 model](https://c4model.com/). |
| **Michael Nygard** | Production resilience, stability patterns, and failure-oriented system design. | [Pragmatic Bookshelf — Release It!](https://pragprog.com/titles/mnee2/release-it-second-edition/). |
| **Gregor Hohpe** | Enterprise Integration Patterns, messaging, routing, system integration, and asynchronous architecture. | [Enterprise Integration Patterns](https://www.enterpriseintegrationpatterns.com/) and [Gregor's Ramblings](https://www.enterpriseintegrationpatterns.com/ramblings.html). |
| **Chris Richardson** | Microservice patterns, transactional outbox, sagas, idempotent consumers, and distributed transactions. | [microservices.io](https://microservices.io/). |
| **Pat Helland** | Distributed data ownership, asynchronous communication, and the limits of distributed transactions. | [ACM Queue — Life Beyond Distributed Transactions](https://queue.acm.org/detail.cfm?id=3025012). |
| **Frank de Jonge** | PHP messaging, message envelopes, event-driven integration, and practical application architecture. | [Frank de Jonge's blog](https://blog.frankdejonge.nl/). |
| **Udi Dahan** | Service boundaries, messaging, domain events, and distributed business processes. | [Udi Dahan's blog](https://udidahan.com/). |

## Persistence, databases, and PHP ORM architecture

| Person / organization | Relevance | Where to find their work |
|---|---|---|
| **Martin Fowler** | Repository, Data Mapper, Active Record, Unit of Work, Identity Map, and other enterprise persistence patterns. | [EAA Catalog](https://martinfowler.com/eaaCatalog/). |
| **Vlad Mihalcea** | ORM behavior, SQL performance, fetching strategies, database optimization, and persistence pitfalls. | [Vlad Mihalcea's blog](https://vladmihalcea.com/). |
| **Matthias Noback** | PHP architecture, persistence boundaries, domain modeling, and ORM-independent design. | [Articles](https://matthiasnoback.nl/posts/). |
| **Marco Pivetta (Ocramius)** | PHP object modeling, Doctrine ORM internals, proxies, and persistence implementation. | [Ocramius on GitHub](https://github.com/Ocramius). |
| **Benjamin Eberlei** | Doctrine ORM and DBAL, PHP persistence, and database abstraction. | [Benjamin Eberlei on GitHub](https://github.com/beberlei) and [Doctrine](https://www.doctrine-project.org/). |
| **Doctrine maintainers** | Authoritative behavior and current guidance for Doctrine ORM and DBAL. | [Doctrine documentation](https://www.doctrine-project.org/projects/doctrine-orm/en/current/). |

## Application architecture, dependency injection, and web presentation

| Person / organization | Relevance | Where to find their work |
|---|---|---|
| **Matthias Noback** | PHP application architecture, service design, dependency injection, layers, and ports and adapters. | [Articles](https://matthiasnoback.nl/posts/). |
| **Paul M. Jones** | Action-Domain-Responder, HTTP boundary design, and PHP application architecture. | [Action-Domain-Responder project](https://github.com/pmjones/adr), including [MVC-MODEL-2](https://github.com/pmjones/adr/blob/master/MVC-MODEL-2.md). |
| **Mark Seemann** | Dependency injection, Pure DI, composition roots, and the distinction between dependency injection and service location. | [ploeh blog](https://blog.ploeh.dk/). |
| **Fabien Potencier** | Symfony architecture, dependency injection, framework design, and framework evolution. | [Symfony blog](https://symfony.com/blog) and [Symfony documentation](https://symfony.com/doc/current/index.html). |
| **Frank de Jonge** | PHP messaging and application integration. | [Frank de Jonge's blog](https://blog.frankdejonge.nl/). |
| **Freek Van der Herten** | Practical Laravel architecture, package design, and patterns used in production PHP applications. | [Freek.dev](https://freek.dev/). |
| **Paul M. Jones** | HTTP request/response separation and the Action-Domain-Responder pattern. | [ADR project](https://github.com/pmjones/adr). |

## PHP frameworks and ecosystem maintainers

Framework-specific advice should be checked against current official documentation, source code, release notes, and maintainer explanations. Independent articles are useful supplements but may describe outdated versions or personal preferences.

| Person / organization | Relevance | Where to find their work |
|---|---|---|
| **Taylor Otwell** | Laravel creator; framework conventions, container, application lifecycle, and framework direction. | [Taylor Otwell on GitHub](https://github.com/taylorotwell), [Laravel documentation](https://laravel.com/docs), and [Laravel News](https://laravel-news.com/). |
| **Fabien Potencier** | Symfony creator; framework architecture, dependency injection, and long-term design. | [Symfony blog](https://symfony.com/blog) and [documentation](https://symfony.com/doc/current/index.html). |
| **CakePHP core team** | CakePHP conventions, ORM, application structure, and framework integration. | [CakePHP on GitHub](https://github.com/cakephp) and [CakePHP Book](https://book.cakephp.org/). |
| **Benjamin Eberlei and Doctrine maintainers** | Doctrine ORM/DBAL design and persistence behavior. | [Doctrine documentation](https://www.doctrine-project.org/). |
| **Laminas / Mezzio maintainers** | Middleware-based PHP applications, service configuration, and framework integration. | [Laminas documentation](https://docs.laminas.dev/). |
| **Slim maintainers** | Lightweight HTTP application structure and middleware. | [Slim documentation](https://www.slimframework.com/docs/v4/). |
| **CodeIgniter maintainers** | Framework lifecycle, services, routing, and integration guidance. | [CodeIgniter user guide](https://codeigniter.com/user_guide/). |
| **Yii maintainers** | Framework architecture, application components, and integration. | [Yii guide](https://www.yiiframework.com/doc/guide). |
| **Tomas Votruba** | Automated PHP refactoring, Rector, and large-scale code modernization. | [Rector](https://getrector.com/) and [Tomas Votruba's site](https://tomasvotruba.com/). |

## Architecture migration and legacy modernization

| Person / organization | Relevance | Where to find their work |
|---|---|---|
| **Martin Fowler** | Strangler Fig, refactoring, legacy displacement, transitional architecture, and incremental modernization. | [Patterns of Legacy Displacement](https://martinfowler.com/articles/patterns-legacy-displacement/), [Strangler Fig Application](https://martinfowler.com/bliki/StranglerFigApplication.html), and [uncovering mainframe seams](https://martinfowler.com/articles/uncovering-mainframe-seams.html). |
| **Michael Feathers** | Characterization tests, seams, dependency-breaking techniques, and safely changing legacy systems. | *Working Effectively with Legacy Code* (Pearson listing: [book](https://www.pearson.com/en-us/subject-catalog/p/working-effectively-with-legacy-code/P200000000138)). |
| **Sam Newman** | Incremental monolith decomposition, service boundaries, and migration strategies. | [Sam Newman's writing](https://samnewman.io/writing/). |
| **Paul Hammant** | Branch by Abstraction, parallel change, and incremental replacement. | [Branch by Abstraction](https://paulhammant.com/2013/07/14/branch-by-abstraction/). |
| **Tomas Votruba** | Automated PHP refactoring and Rector-based modernization. | [Rector](https://getrector.com/) and [Tomas Votruba's site](https://tomasvotruba.com/). |
| **Thoughtworks contributors** | Evolutionary architecture, modernization, technology radar, and practical delivery experience. | [Thoughtworks Technology Radar](https://www.thoughtworks.com/radar). |

## Security architecture

For security guidance, standards bodies and specialist practitioners should take precedence over general architecture commentary. Use versioned standards and primary guidance wherever possible.

| Person / organization | Relevance | Where to find their work |
|---|---|---|
| **OWASP** | Application security, authentication, authorization, secure development, threat modeling, and security testing. | [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/), [Secure Application Development](https://owasp.org/www-project-secure-application-development/), and [OWASP projects](https://owasp.org/). |
| **Tanya Janca** | Application security, secure development practices, and developer-focused security education. | [SheHacksPurple](https://shehackspurple.ca/). |
| **Adam Shostack** | Threat modeling methods and practical security design. | [Adam Shostack's site](https://shostack.org/). |
| **Ross Anderson** | Security engineering, systems thinking, and the economics of security. | [Security Engineering book and resources](https://www.cl.cam.ac.uk/~rja14/book.html). |
| **Daniel Miessler** | Security engineering, threat analysis, and practical security frameworks. | [Daniel Miessler's site](https://danielmiessler.com/). |

## Testing strategy and test engineering

| Person / organization | Relevance | Where to find their work |
|---|---|---|
| **Kent Beck** | Test-driven development, feedback loops, and design through tests. | [Kent Beck's site](https://kentbeck.com/). |
| **Martin Fowler** | Test automation, test doubles, test strategy, and the test pyramid. | [Software Testing Guide](https://martinfowler.com/testing/) and [Practical Test Pyramid](https://martinfowler.com/articles/practical-test-pyramid.html). |
| **Sebastian Bergmann** | PHPUnit, PHP testing practices, and test infrastructure. | [Sebastian Bergmann's site](https://sebastian-bergmann.de/) and [PHPUnit documentation](https://docs.phpunit.de/). |
| **Michael Feathers** | Characterization tests, seams, and testing legacy systems before refactoring. | *Working Effectively with Legacy Code* (see [book listing](https://www.pearson.com/en-us/subject-catalog/p/working-effectively-with-legacy-code/P200000000138)). |
| **Ham Vocke** | Practical test-pyramid guidance and balancing test levels. | [The Practical Test Pyramid](https://martinfowler.com/articles/practical-test-pyramid.html). |
| **Gert de Pagter** | Practical PHP testing, PHPUnit, and test engineering. | [BackendTea](https://backendtea.com/). |

## Foundational pattern authors

| Person | Relevance | Where to find their work |
|---|---|---|
| **Erich Gamma** | Co-author of the Gang of Four design-pattern catalog; object-oriented design patterns. | *Design Patterns: Elements of Reusable Object-Oriented Software*. |
| **Richard Helm** | Co-author of the Gang of Four design-pattern catalog. | *Design Patterns: Elements of Reusable Object-Oriented Software*. |
| **Ralph Johnson** | Co-author of the Gang of Four design-pattern catalog; object-oriented design and patterns. | *Design Patterns: Elements of Reusable Object-Oriented Software*. |
| **John Vlissides** | Co-author of the Gang of Four design-pattern catalog. | *Design Patterns: Elements of Reusable Object-Oriented Software*. |
| **Gang of Four (Gamma, Helm, Johnson, and Vlissides)** | Foundational catalog of reusable object-oriented design patterns, including Strategy, Factory, Builder, Template Method, Composite, State, Memento, Visitor, Mediator, and Observer. | *Design Patterns: Elements of Reusable Object-Oriented Software*. |

## Research cautions

1. **Influence is not proof.** A well-known author can be wrong, overly broad, or writing outside their strongest area.
2. **Separate general principles from ecosystem-specific advice.** A .NET or Java example may illuminate an architectural principle without being directly transferable to PHP.
3. **Check dates and versions.** Framework, ORM, language, and security recommendations can age quickly.
4. **Seek counterarguments.** For each significant pattern, look for credible accounts of when it adds cost, fails, or is unnecessary.
5. **Prefer precise attribution.** Cite the particular article or chapter that supports a proposed change, not merely an author's homepage.
6. **Do not treat this index as exhaustive.** Add specialists when a research question exposes a gap.

## Relationship to the repository

The skills distill established, framework-agnostic software-design literature into a curated synthesis for AI agents, not original research. In particular:

- **Martin Fowler, *Patterns of Enterprise Application Architecture* (PoEAA / the EAA Catalog)** is the foundation for the boundary-protection patterns (Remote Facade, DTO, Gateway, Mapper, Special Case, Plugin), the data-source spectrum (Table/Row Data Gateway, Active Record, Data Mapper), and the Object-Relational patterns (Unit of Work, Identity Map, etc.).
- **Martin Fowler's bliki and articles** inform the modernization patterns: [Strangler Fig Application](https://martinfowler.com/bliki/StranglerFigApplication.html), [Patterns of Legacy Displacement](https://martinfowler.com/articles/patterns-legacy-displacement/) (Transitional Architecture, Event Interception, Legacy Mimic, Divert the Flow, Revert to Source, Feature Parity, Legacy Seam, Conway's Law), and [uncovering mainframe seams](https://martinfowler.com/articles/uncovering-mainframe-seams.html).
- **Gamma, Helm, Johnson & Vlissides, *Design Patterns* (the "Gang of Four")** provide the GoF pattern references in the domain, application-layer, persistence, dependency-injection, and event-sourcing skills (Strategy, Factory, Builder, Template Method, Composite, State, Memento, Visitor, Mediator, Observer).
- **Paul M. Jones, Action-Domain-Responder** is the basis for the `action-domain-responder` skill, including the "Web MVC is really Model 2" correction distilled from [MVC-MODEL-2](https://github.com/pmjones/adr/blob/master/MVC-MODEL-2.md).

The sources above potentially inform these skills:

- `php-domain-modeling`
- `bounded-contexts`
- `domain-events`
- `event-sourcing`
- `application-layer`
- `action-domain-responder`
- `dependency-injection`
- `framework-integration`
- `persistence-patterns`
- `architecture-patterns`
- `distribution-patterns`
- `infrastructure-boundaries`
- `reliable-messaging`
- `architecture-migration`
- `testing-strategy`
- `security-architecture`

Keep this catalog as an index. Put the most relevant, specific references beside the skill they support, and preserve the reasoning and caveats in the skill itself.
