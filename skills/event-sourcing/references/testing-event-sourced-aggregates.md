# Testing Event-Sourced Aggregates

Event-sourced aggregates are exceptionally testable because they have no infrastructure dependencies. Tests run in-memory with plain PHP.

## Test Event Production

Given a command, assert the aggregate records the expected events.

```php
final class OrderTest extends TestCase
{
    public function test_paying_an_order_records_order_paid_event(): void
    {
        $order = Order::start($orderId, $accountId);

        $order->pay($paidAt);

        $events = $order->releaseEvents();

        $this->assertCount(1, $events);
        $this->assertInstanceOf(OrderPaid::class, $events[0]);
    }
}
```

## Test Event Application

Given a stream of events, assert the aggregate reaches the expected state.

```php
final class OrderTest extends TestCase
{
    public function test_replaying_events_restores_state(): void
    {
        $events = [
            new OrderStarted($orderId, $accountId),
            new OrderPaid($orderId, $paidAt),
        ];

        $order = Order::reconstituteFrom($events);

        $this->assertTrue($order->isPaid());
    }
}
```

## Test Invariant Protection

Assert that illegal state transitions are rejected.

```php
final class OrderTest extends TestCase
{
    public function test_cannot_pay_an_already_paid_order(): void
    {
        $order = Order::start($orderId, $accountId);
        $order->pay($paidAt);

        $this->expectException(DomainException::class);
        $order->pay($laterDate);
    }
}
```

For deciders, the same three tests become one shape: given events (folded with evolve), when a command (decide), then the expected events or refusal. See [decider-pattern.md](decider-pattern.md).

For command-context implementations, also assert the derived command context from relevant facts, and that irrelevant events do not influence the decision; test concurrency assumptions separately from the pure decision logic.

## Further Test Categories (integration level)

These need the real event store (or a test double with matching semantics):

- **Replay:** historical event sequences remain processable after code changes.
- **Projection correctness:** events produce the correct read models.
- **Rebuild equality:** full rebuilds produce the same result as incremental processing.
- **Concurrency:** conflicting decisions cannot both be accepted.
- **Idempotency:** duplicate delivery does not duplicate effects.
- **Upcasting:** historical event schemas convert correctly.
- **Reactor behavior:** correct external behavior, retries, and duplicate handling.

Integration tests also verify what in-memory tests cannot: event-store persistence, conditional append semantics, transactions, and publication guarantees. A store double used for concurrency or conditional-append tests must implement the same conditional semantics as the real store; otherwise it proves only wiring, not correctness.

## Key Rules

- Construct aggregates directly for command tests, with `new` or a named constructor such as `Order::start()`; never through a repository or event store.
- For state tests, use a `reconstituteFrom(array $events)` factory method that applies each event via the aggregate's `apply()` or `whenXxx()` methods.
- Never boot a framework, database, or event store for domain tests.
- Assert on event types and payloads, not on internal method calls.
