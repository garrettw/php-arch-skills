# Correcting Mistakes and Evolving Event Schemas

Recorded facts are immutable. Before correcting anything, distinguish three situations: an incorrect *interpretation* of history (the events are right, a derived model is wrong), an incorrect *business outcome* (the events faithfully record something that should not have happened), and an incorrectly *represented* fact (the event schema or semantics are outdated).

## 1. A Projection Is Incorrect

The stored events are correct; the derived state is wrong.

1. Correct the projection logic.
2. Discard or replace the incorrect derived state.
3. Rebuild the projection from the original event history.
4. Verify the rebuilt result — a full rebuild must produce the same result as incremental processing.

Do not modify source events to repair derived state. A rebuild must not trigger emails, payments, webhooks, or other external side effects — configure side-effect subscribers to start from the current position, never from the beginning.

## 2. A Business Outcome Was Incorrect

If an actual business operation produced the wrong result, preserve the fact that it happened and append a correcting or compensating event:

- `PaymentRefunded`
- `InvoiceAmountCorrected`
- `OrderCancelled`
- `InventoryAdjustmentRecorded`

The history then explains both the original outcome and its correction, including the actor and reason when appropriate. Never edit the original events to make the mistake disappear.

### Correction as a Feature

When corrections are a recurring business need, design them as an explicit capability rather than an ad hoc script:

- Record stable identifiers, actor, reason, and the affected event or business reference so affected history can be found reliably.
- Make correction operations idempotent; a retried batch must not apply the same correction twice.
- Re-check for later corrections before overwriting or superseding derived state.
- Preserve what was corrected and why; do not hide the correction only in a projection.

Bulk correction tooling is workflow-specific. Treat any metadata fields such as build or batch identifiers as examples, not mandatory event fields.

## 3. An Event Schema Has Changed

When event payload structures evolve:

- Prefer backward-compatible additions (new optional fields) when practical.
- Introduce explicit schema versions for breaking changes.
- Use pure upcasters to convert historical representations as they are read, so old events remain readable by current code.

An upcaster changes how an event is interpreted or represented in memory. It never rewrites the stored payload:

```php
final class OrderPaidUpcaster
{
    /** @param array<string, mixed> $payload @return array<string, mixed> */
    public function upcast(array $payload, int $fromVersion): array
    {
        if ($fromVersion < 2) {
            // v1 stored a single `amount`; v2 splits net + tax
            $payload['netAmount'] = $payload['amount'];
            $payload['taxAmount'] = 0;
            unset($payload['amount']);
        }

        return $payload;
    }
}
```

## 4. Event Semantics Have Changed

A change in business meaning is not a schema change. If a new event carries different meaning, prefer a new event type over silently redefining what an existing historical event represents. Never assume renaming a class or property is harmless — stored events reference type names and fields, not classes, and may have been written years ago.

## 5. Personal Data Must Be Erased

Immutable history complicates privacy and retention requirements. Address privacy at event-design time:

- Minimize personal data stored in events.
- Separate sensitive information from immutable business facts, or reference separately managed personal data when historical reconstruction permits.
- Use crypto-shredding where appropriate: encrypt personal fields per person, then delete the key to make the data unreadable while the stream stays intact.
- Support anonymization, tombstoning, or explicitly governed retention when required.

Crypto-shredding is not automatically sufficient for every legal or regulatory requirement (e.g., some erasure obligations demand more than unreadability). Validate the actual obligations before choosing an approach.

Library and database support for encryption, crypto-shredding, and upcasting varies; check the current version's documentation and test the actual deletion/read behavior rather than assuming a feature covers your obligations.

## 6. A Stream Is Fundamentally Unusable (Last Resort)

When a stream cannot be processed correctly at all, an explicit, audited migration may transform historical events into a new stream or event history:

1. Copy and transform events into the new stream; keep the old stream untouched.
2. Preserve provenance — record the transformation applied and why.
3. Verify the transformed history before switching readers.
4. Record the migration itself, and obtain explicit approval before proceeding.

Never silently rewrite or delete stored events. This changes the representation of authoritative history and is a significant operation, not an ordinary correction.
