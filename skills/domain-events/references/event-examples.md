# Domain Event Examples

> **When to read:** Implementing the domain event shape, recording events, choosing same-transaction vs outbox delivery, or writing integration event contracts. For the decision guidance and transaction rules, read the main [domain-events skill](../SKILL.md).


This document demonstrates the Record-Then-Publish pattern and how to choose between same-transaction in-process dispatch and durable outbox publication.

## 1. The Domain Event Shape

Keep it simple, immutable, and strictly typed.

```php
namespace App\Billing\Domain\Event;

use DateTimeImmutable;

final class SubscriptionPaid
{
    public function __construct(
        public readonly string $accountId,
        public readonly string $subscriptionId,
        public readonly string $tierName,
        public readonly DateTimeImmutable $paidAt,
    ) {}
}
```

Message/event IDs, schema versions, correlation/causation, and recorded timestamps belong to the message envelope, outbox row, or event-store metadata unless the domain itself needs them.

## 2. Recording the Event (Domain Layer)

The domain object (aggregate root) makes the decision and records the fact, but does not publish it to the framework.

```php
namespace App\Billing\Domain;

use App\Billing\Domain\Event\SubscriptionPaid;
use DateTimeImmutable;

class Subscription
{
    private array $recordedEvents = [];
    private bool $isPaid = false;

    // ... constructor, etc.

    public function markAsPaid(DateTimeImmutable $now): void
    {
        if ($this->isPaid) {
            return;
        }

        $this->isPaid = true;

        // Record the event internally
        $this->recordedEvents[] = new SubscriptionPaid(
            $this->accountId,
            $this->id,
            $this->tierName,
            $now
        );
    }

    /**
     * @return list<object>
     */
    public function releaseEvents(): array
    {
        $events = $this->recordedEvents;
        $this->recordedEvents = [];
        return $events;
    }
}
```

## 3. Branch A: Same-Transaction In-Process Handling

Use this only when an in-process reaction must commit or fail atomically with the producer, the handlers use the same database transaction, and no external I/O occurs. Dispatch is not publication. If one known reaction is required, a direct call is usually clearer.

```php
namespace App\Billing\Application\Command;

use App\Billing\Domain\SubscriptionRepository;
use App\Platform\Transaction\TransactionManager;
use Psr\Clock\ClockInterface;

final class ProcessPaymentHandler
{
    public function __construct(
        private SubscriptionRepository $repository,
        private TransactionManager $transactions,
        private InProcessEventDispatcher $events,
        private ClockInterface $clock,
    ) {}

    public function handle(ProcessPaymentCommand $command): void
    {
        $this->transactions->run(function () use ($command): void {
            $subscription = $this->repository->get($command->subscriptionId);

            // 1. Act: the domain decides and records the event
            $subscription->markAsPaid($this->clock->now());
            $events = $subscription->releaseEvents();

            // 2. Persist state
            $this->repository->save($subscription);

            // 3. Invoke same-context handlers in this same DB transaction.
            //    A handler exception rolls the transaction back.
            //    Handlers must not send email, call HTTP, or perform external I/O.
            foreach ($events as $event) {
                $this->events->dispatch($event);
            }
        });
        // No relay and no post-commit dispatch on this path.
    }
}
```

Make flush/commit ordering explicit at the application transaction boundary and do not dispatch domain events from ORM lifecycle callbacks, listeners, model events, or save hooks.

With Doctrine, discard a closed `EntityManager` after a flush failure and rollback. With Active Record ORMs, ensure the explicit transaction covers both model writes and handler work.

See [transaction-boundaries.md](../../persistence-patterns/references/transaction-boundaries.md) for the canonical per-ORM rules.

## 4. Branch B: Durable Publication with Outbox (Integration Path)

When delivery must survive commit, or the event crosses a context boundary asynchronously, write the event to an outbox in the same transaction as the state change. A relay publishes after commit; consumers must be idempotent.

```php
namespace App\Billing\Application\Command;

use App\Billing\Domain\SubscriptionRepository;
use App\Platform\Outbox\Outbox;
use App\Platform\Transaction\TransactionManager;
use Psr\Clock\ClockInterface;

final class ProcessPaymentHandler
{
    public function __construct(
        private SubscriptionRepository $repository,
        private Outbox $outbox,
        private TransactionManager $transactions,
        private ClockInterface $clock,
    ) {}

    public function handle(ProcessPaymentCommand $command): void
    {
        $this->transactions->run(function () use ($command): void {
            $subscription = $this->repository->get($command->subscriptionId);

            // 1. Act: the domain decides and records the event
            $subscription->markAsPaid($this->clock->now());

            // 2. Persist state and events atomically
            $this->repository->save($subscription);
            $this->outbox->record(...$subscription->releaseEvents());
        });
        // 3. The outbox relay publishes after commit; nothing is dispatched here.
    }
}
```

## 5. Crossing to Another Context (Integration Event Contract)

Billing translates its internal `SubscriptionPaid` into a published integration contract (for example, in the outbox relay or a small translator). Entitlements consumes only the contract, asynchronously and idempotently.

The contract is owned by Billing and lives in a Published Language/`Contracts` namespace, not in Shared Kernel model code.

```php
namespace App\Contracts\Billing;

/** Published integration contract, version 1. Owned by Billing; change by adding a new version. */
final class SubscriptionPaidV1
{
    public function __construct(
        public readonly string $messageId,
        public readonly string $accountId,
        public readonly string $tierName,
        public readonly string $paidAt, // ISO 8601
    ) {}
}
```

```php
namespace App\Entitlements\Interface\Messaging;

use App\Contracts\Billing\SubscriptionPaidV1;
use App\Entitlements\Application\Command\GrantAccessCommand;
use App\Entitlements\Application\Command\GrantAccessHandler;

final class GrantAccessOnSubscriptionPaid
{
    public function __construct(private GrantAccessHandler $handler) {}

    public function __invoke(SubscriptionPaidV1 $message): void
    {
        // Translate the published fact into a local command. The handler runs its own
        // transaction and records $message->messageId in its inbox, so redelivery is a no-op.
        $this->handler->handle(new GrantAccessCommand(
            accountId: $message->accountId,
            tierName: $message->tierName,
            causationId: $message->messageId,
        ));
    }
}
```
