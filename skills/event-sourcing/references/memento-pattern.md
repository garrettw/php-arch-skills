# Memento Pattern and Event-Sourced Snapshots

The **Memento** pattern captures and externalizes an object's internal state so it can be restored later without violating encapsulation.

- **When:** You need to save and restore an object's state, such as undo/redo, checkpoints, or reconstruction at a point in time.
- **In CRUD systems:** A Memento can preserve a snapshot of mutable state.
- **In Event Sourcing:** The event history reconstructs state by replaying immutable changes. Periodic snapshots can shorten the replay process.

Event Sourcing and Memento are related but distinct. Event Sourcing stores the authoritative sequence of changes; a snapshot stores a derived representation of state at a particular point in that sequence.

## Event-Sourced Snapshots

A snapshot is a disposable performance optimization. It is not an alternative source of truth.

For an aggregate-based event-sourced system, snapshotting works as follows:

1. Load the aggregate's event stream.
2. Reconstruct its state by replaying events.
3. When reconstruction becomes expensive, capture the resulting state.
4. Persist the snapshot alongside the stream identity and the exact event position or stream version it represents.
5. On subsequent loads, restore the latest valid snapshot and replay only events after its recorded position.

Conceptually:

```php
$snapshot = $snapshotStore->load($streamId);

if ($snapshot !== null && $snapshot->isCompatible()) {
    $aggregate = $aggregateFactory->restore($snapshot->state);
    $events = $eventStore->readStream(
        $streamId,
        afterVersion: $snapshot->streamVersion,
    );
} else {
    $aggregate = $aggregateFactory->create();
    $events = $eventStore->readStream($streamId);
}

foreach ($events as $event) {
    $aggregate->apply($event);
}
```

This is illustrative pseudocode. The actual interfaces depend on the implementation.

### Snapshot Design Requirements

- **Record the exact position:** A snapshot must identify the complete event prefix it represents. Never replay events already included in the snapshot or skip events after it.
- **Preserve stream identity:** A snapshot must be associated with the correct aggregate or stream.
- **Version snapshots:** Record a snapshot schema or state version so incompatible snapshots can be rejected and rebuilt.
- **Keep snapshots disposable:** If a snapshot is missing, corrupt, or incompatible, reconstruct state from the authoritative event history.
- **Rebuild safely:** Snapshots can be generated asynchronously, without blocking the write path. Ensure a stale background snapshot cannot overwrite a newer valid snapshot.
- **Keep replay deterministic:** Restoring a snapshot and replaying the remaining events must produce the same state as replaying the complete event history.

### Snapshot Compatibility and Evolution

Snapshots contain derived application state, not historical business facts.

When event-processing logic or the aggregate's state representation changes, an existing snapshot may no longer be compatible.

Possible approaches:

- Rebuild the snapshot from events.
- Introduce a snapshot schema version and an explicit migration.
- Discard incompatible snapshots and fall back to full replay.

Do not modify authoritative events to accommodate snapshot changes.

### Snapshots and Command-Context Event Sourcing

Traditional aggregate snapshots optimize reconstruction of an individual stream.

They do not automatically optimize queries that span multiple event types, streams, or capabilities.

For command-context consistency, use projections or other query-specific derived state when broad event-history queries become expensive. Such derived state must retain its event position and participate in conditional append validation.

See [command-context-consistency.md](command-context-consistency.md).

## Object Encapsulation

In an object-oriented aggregate:

- The aggregate should control how its state is captured and restored.
- Snapshot creation should not require external code to access private properties.
- Snapshot restoration should not bypass aggregate invariants or introduce external side effects.
- The snapshot should remain an opaque persistence representation outside the aggregate.

In a functional Decider implementation, state is already explicit data. A snapshot can simply serialize the result of folding events through `evolve()`, together with its stream position and schema version.

In either approach, snapshots must remain derived and disposable.

## Testing Snapshots

Test at least the following:

1. Restoring a snapshot and replaying the remaining events produces the same state as replaying the complete history.
2. A snapshot at stream version N does not replay events at or before N.
3. An invalid or incompatible snapshot causes a full reconstruction from events.
4. A snapshot generated asynchronously cannot replace a newer valid snapshot with an older one.
5. Snapshot generation does not trigger external side effects.
6. Snapshot serialization and restoration preserve all state needed for subsequent business decisions.

## Performance Guidance

Do not introduce snapshots merely because Event Sourcing is being used.

Consider them when:

- Individual streams have become sufficiently long.
- Event application is computationally expensive.
- Aggregate reconstruction materially affects latency or resource consumption.

Base the decision on measurements, stream characteristics, and acceptable reconstruction times rather than a universal event-count threshold.

See [event-store-optimization.md](event-store-optimization.md) for broader optimization guidance.

## Related

- [Event Sourcing](../SKILL.md): Events as authoritative history and snapshots as derived state.
- [Event Store Schema, Consistency, and Conditional Append](event-store-schema-and-append.md): Event persistence, sequencing, stream positions, and conditional appends.
- [Event Store Optimization](event-store-optimization.md): When snapshots and other performance optimizations are justified.
- [Memento in PHP Domain Modeling](../../php-domain-modeling/references/behavioral-structural-patterns.md): Memento as a behavioral design pattern.
