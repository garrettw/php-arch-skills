# Modeling Events

> **When to read:** Naming or shaping domain events, deciding event granularity, or choosing which facts an event should carry.

## Modeling Rules

1. **Model decisions, not database operations.** An event expresses a meaningful business fact, not a row update. If you cannot describe an event without saying "and," it might be two events.
2. **Capture sufficient information.** Preserve the facts needed to reconstruct state and make future decisions without mutable external dependencies.
3. **Preserve business intent.** Prefer `OrderCancelled` over `OrderUpdated` when cancellation is the meaningful decision.
4. **Avoid property-update fragmentation.** One event per field can split a single business decision into meaningless pieces.
5. **Avoid indiscriminate whole-record events.** A generic event carrying the entire record on every update discards intent and forces subscribers to diff state.
6. **Match granularity to actual decisions.** Coarse events are appropriate when a single action genuinely produces the whole record. Fine-grained events are appropriate for distinct partial decisions.
7. **Listen to consumers.** If multiple event types always receive identical handling and have no independent business meaning, reconsider whether they should be separate.
8. **Use ubiquitous language and past tense.** Avoid generic names such as `CustomerUpdated`.

If one business decision changes several fields, one event may be appropriate. Do not split an operation merely to produce more granular events.

### Event Granularity Examples

| Poor Modeling | Better Modeling |
|---|---|
| `CustomerUpdated` on every update | `CustomerEmailChanged`, `CustomerRelocated`, or `CustomerProfileEdited` |
| `OrderRowUpdated` | `OrderItemAdded`, `OrderConfirmed`, or `OrderCancelled` |
| One event per field regardless of intent | One event per meaningful business decision |
| One enormous event containing every field | Events containing the information relevant to the actual decision |

Names should express business facts rather than database operations. For example, prefer `OrderPlaced` when placing an order is the meaningful business event; `OrderCreated` is appropriate only when creation itself is the relevant domain fact.
