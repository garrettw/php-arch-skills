# Test Patterns by Architecture Layer

Examples of appropriate testing styles for different architectural layers.

## 1. Domain Test (Pure PHP)

Notice the lack of mocks, databases, or frameworks. Just objects and behavior.

```php
namespace App\Test\TestCase\Billing\Domain;

use App\Billing\Domain\Subscription;
use App\Billing\Domain\ValueObject\Money;
use PHPUnit\Framework\TestCase;

class SubscriptionTest extends TestCase
{
    public function testMarkAsPaidTransitionsStateAndRecordsEvent(): void
    {
        // Given
        $subscription = new Subscription(id: 'sub-123', isPaid: false);
        $now = new \DateTimeImmutable('2024-01-01 12:00:00');

        // When
        $subscription->markAsPaid($now);

        // Then
        $this->assertTrue($subscription->isPaid());
        
        $events = $subscription->releaseEvents();
        $this->assertCount(1, $events);
        $this->assertEquals('sub-123', $events[0]->subscriptionId);
    }
}
```

## 2. Mapper Test

Verify the translation between the framework's data structure and the pure domain object.

```php
namespace App\Test\TestCase\Billing\Infrastructure\Persistence;

use App\Billing\Infrastructure\Persistence\SubscriptionMapper;
use App\Billing\Domain\Subscription;
use PHPUnit\Framework\TestCase;

class SubscriptionMapperTest extends TestCase
{
    public function testMapsOrmEntityToDomainObject(): void
    {
        $mapper = new SubscriptionMapper();
        
        // Given an ORM entity (mocked or real, depending on framework)
        $entity = new \stdClass(); // Simplified for example
        $entity->id = 'sub-123';
        $entity->status = 'active';
        $entity->paid_at = '2024-01-01 12:00:00';
        
        // When
        $domainObject = $mapper->toDomain($entity);
        
        // Then
        $this->assertInstanceOf(Subscription::class, $domainObject);
        $this->assertEquals('sub-123', $domainObject->getId());
        $this->assertTrue($domainObject->isPaid());
    }
}
```

## 3. Handler Test (Integration Style)

For handlers, using a real database and real domain objects provides much higher confidence than mocking every repository call.

```php
namespace App\Test\TestCase\Billing\Application\Command;

use App\Billing\Application\Command\ProcessPaymentHandler;
use App\Billing\Application\Command\ProcessPaymentCommand;
use App\Billing\Domain\Event\SubscriptionPaid;
use App\Test\Fixture\SubscriptionFixture; // Framework-specific fixture builder
use PHPUnit\Framework\TestCase;

class ProcessPaymentHandlerTest extends TestCase // or Framework integration base class
{
    public function testSuccessfullyProcessesPaymentAndSaves(): void
    {
        // Given
        $subscriptionId = SubscriptionFixture::createUnpaidInDatabase();
        $handler = $this->getContainer()->get(ProcessPaymentHandler::class);
        $command = new ProcessPaymentCommand($subscriptionId);

        // When
        $handler->handle($command);

        // Then
        $updatedRecord = $this->fetchFromDatabase('subscriptions', ['id' => $subscriptionId]);
        $this->assertEquals('paid', $updatedRecord['status']);

        // Conventional persistence: verify state + outbox row share the transaction
        $this->assertEventRecordedInOutbox(SubscriptionPaid::class);
    }
}
```

Choose handler assertions according to the delivery path (see [domain-events](../../domain-events/SKILL.md)):

- **Durable event-store feed:** Assert that the authoritative event append succeeds and that the committed event is available to the feed. Test publication and checkpoint behavior separately: advance the checkpoint only after durable broker acknowledgment, and verify that a crash between publication and checkpoint persistence can cause a duplicate but not lost delivery. Assert consumer idempotency independently.
- **Same-transaction in-process:** Assert producer and handler state changes. Make the in-process handler throw and assert both changes roll back. Do not expect an outbox row.
- **Best-effort after commit:** Assert the committed producer state and that the reaction runs after commit. Do not assert rollback of a post-commit or external effect.
- **Durable outbox:** Assert state and outbox row commit or roll back together (as in the example above), and cover relay duplication separately.
- **Consumer:** Deliver the same message twice and assert the business effect is applied once.

## Domain Event Testing (The Three Levels)

When testing domain events, test them where they matter:

1. **In the Domain Test:** Assert that the aggregate recorded the correct event in memory.
2. **In the Handler Test:** Assert the outcome for the chosen delivery path: rolled-back state and handler effects for a same-transaction in-process handler; a committed state change for best-effort post-commit handling; an outbox row written in the same transaction as the state change for conventional durable publication; or an authoritative event append for event-sourced durable publication.
3. **In the Consumer Test:** Pass a manually constructed message to the consumer and assert it performs the expected effect (like calling a local command handler), and that delivering the same message twice has the effect only once.
