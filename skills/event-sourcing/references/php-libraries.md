# PHP Event Sourcing Libraries

This reference covers the main PHP libraries for implementing Event Sourcing and when to choose each.
> **Verified:** 19 December 2026. Roadmaps, features, and versions change. Check current docs, release tags, license, and PHP compatibility before choosing.

> **Batteries-included scale (low → high):** EventSauce (small, composable) → Ecotone (architecture/messaging layer with event-sourcing features) → Patchlevel Event Sourcing (adds its own operational tooling: subscription engine, migrations, CLI, admin UI, PHPStan/PHPUnit helpers). "More batteries" means more to learn but less you wire yourself.

## EventSauce

**Best for:** Teams that want control and composability without a full framework.

- Docs: https://eventsauce.io/docs

EventSauce is a small, focused library. It does not require CQRS, a command bus, or a specific framework. Key ideas:
- An `AggregateRoot` interface, usually implemented with the `AggregateRootBehaviour` trait, providing `recordThat()` and dispatching each event to an `apply{EventName}()` method
- Events are plain PHP objects; serialization and message metadata (aggregate ID, version, timestamps) are handled by EventSauce's message layer, not by an event base class
- Decoupled from any bus or dispatcher
- Copy-able implementation — you can fork and own it

**Trade-off:** Less "batteries included" than Ecotone or Patchlevel. You wire persistence, projections, messaging, and operations yourself or with smaller packages. Check the current docs/version for the feature set you need.

## Ecotone

**Best for:** Teams wanting an opinionated architecture/messaging layer with attribute-based handlers and event-sourcing features.

- Docs: https://docs.ecotone.tech

Ecotone's current docs describe it as an architecture and messaging framework for Laravel, Symfony, Tempest, and standalone PHP. It provides attributes for command/query/event handlers, event-sourced and state-stored aggregates, projections, process managers/sagas, outbox/deduplication, and related integration features. As of 19 December 2026, the latest Packagist version is `2.0.0-beta.17` (PHP ^8.2), with separate persistence packages such as `ecotone/pdo-event-sourcing` requiring `ecotone/dbal`. Current core Composer metadata does not declare a Prooph dependency, though older persistence docs referenced Prooph-derived types; verify the Composer dependencies for the specific version you install rather than assuming lineage from older descriptions.

**Trade-off:** Opinionated and attribute-heavy, with more concepts to learn than EventSauce. It bundles messaging/CQRS/ES glue, while Patchlevel additionally ships its own operational tooling. If you dislike attributes on domain objects, this may feel intrusive.

## Patchlevel Event Sourcing

**Best for:** Teams that want a framework-agnostic core with first-class Symfony and Laravel integration, plus a broad batteries-included feature set.

- Docs: https://patchlevel.dev/docs
- AI-friendly source: https://patchlevel.dev/llms.txt
- Releases: https://github.com/patchlevel/event-sourcing/releases

The core is framework-agnostic, with official Symfony and Laravel integrations. The event store is interface-based; the built-in implementation uses Doctrine DBAL, supporting PostgreSQL, MySQL, MariaDB, SQLite, and others, and you can plug in your own store.

Features beyond basic snapshots and projections include:
- Subscription engine with catch-up and retries
- Process managers
- Crypto shredding for privacy requirements
- Schema management and migrations
- CLI tooling and an admin UI
- PHPStan extension and PHPUnit helpers

**DCB status:** As of 19 December 2026, the latest stable release is **3.23.3** (published 15 December 2026), and the stable 3.x docs do not list DCB support. Public repository history shows [PR #763 "DCB"](https://github.com/patchlevel/event-sourcing/pull/763) was merged into the unreleased **4.0.x** branch on 22 September 2025; no stable 4.0 release was found. Treat DCB support as an unreleased 4.0 development line and verify its status before relying on it.

**Trade-off:** The most batteries-included of the three libraries here, which means more to learn, but it stays out of your framework choice and domain model. Ecotone bundles bus/CQRS glue; Patchlevel additionally ships operational tooling.

## Historical and Other Options

Prooph EventStore and related libraries were historically influential in PHP event sourcing. As of 19 December 2026, their latest Packagist releases were `prooph/event-sourcing` v5.7.0 (22 March 2021; PHP ^7.3 || ^8.0) and `prooph/event-store` v8.0.0-RC-1 (21 July 2019; PHP ^7.2). Verify current maintenance, PHP version support, and documentation before adopting; do not recommend them by inertia.

## Adoption Checklist

Before choosing a library, verify against its current source/docs:

- Atomic conditional append and the exact concurrency model (stream version, query-based condition, locks).
- Projection checkpoint, rebuild, gap handling, and ordering guarantees.
- Upcasting and schema-evolution support, including how event type names are stored.
- Outbox/feed delivery, idempotency, retry, and deduplication behavior.
- Worker lifecycle under your framework: batching, ORM clearing, connections, signals, and memory.
- Privacy, encryption/crypto-shredding, and retention/archival behavior.
- Framework integration and dependency weight.
- Maintenance activity, release cadence, license, and PHP compatibility.
- Performance under realistic event counts, concurrency, and failure scenarios.
