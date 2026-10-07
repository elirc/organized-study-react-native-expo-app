# Feature 07: Batch Lifecycle Improvements

## What This Feature Adds

Batches now better reflect their lifecycle. The app derives status from actual activity and can update batch status after sales or mortality records consume the remaining pigs.

Main files:

- `src/utils/calculations.ts`
- `src/screens/batches/BatchListScreen.tsx`
- `src/screens/batches/BatchDetailScreen.tsx`
- `src/screens/transactions/SaleFormScreen.tsx`
- `src/screens/transactions/MortalityFormScreen.tsx`
- `tests/calculations.test.ts`

## Senior Engineer Rationale

Batch status is partly user-entered and partly derived from records. For example, a batch may be marked active, but if sales and mortality records reduce the quantity to zero, the app should not keep presenting that batch as active.

The important choice was to centralize lifecycle derivation in `calculations.ts`.

## Derived Lifecycle Helper

`getBatchLifecycleSummary` returns:

```ts
{
  currentQuantity,
  soldQuantity,
  lostQuantity,
  derivedStatus,
  statusLabel,
  message
}
```

This is more useful than returning only a status string because screens often need the related numbers and a user-facing explanation.

Example implementation:

```ts
const derivedStatus =
  batch.status === "closed" ? "closed" : currentQuantity === 0 ? "sold_out" : batch.status;
```

The logic means:

1. If a batch is manually closed, respect that.
2. If no pigs remain, show it as sold out.
3. Otherwise, keep its current status.

## Batch List Usage

`BatchListScreen` uses lifecycle status for filtering and display:

```ts
const lifecycle = getBatchLifecycleSummary(batch, sales, mortalityRecords);
const matchesStatus = statusFilter === "all" || lifecycle.derivedStatus === statusFilter;
```

That means the status filter is based on real batch state, not only the stored field.

## Batch Detail Usage

`BatchDetailScreen` shows a lifecycle note:

```tsx
<Text style={[styles.lifecycleNote, lifecycle.currentQuantity === 0 && styles.lifecycleWarning]}>
  {lifecycle.message}
</Text>
```

This gives the user a plain-English explanation such as:

```txt
No pigs remain in this batch.
```

or:

```txt
8 of 20 pigs remain.
```

## Auto-Status Updates

`SaleFormScreen` updates a batch to `sold_out` when a sale leaves zero pigs:

```ts
const remainingQuantity = getBatchCurrentQuantity(batch, nextSales, mortalityRecords);
if (remainingQuantity === 0 && batch.status === "active") {
  await updatePigBatch({ ...batch, status: "sold_out", updatedAt: now });
}
```

`MortalityFormScreen` updates a batch to `closed` when losses leave zero pigs:

```ts
const remainingQuantity = getBatchCurrentQuantity(batch, sales, nextMortalityRecords);
if (remainingQuantity === 0 && batch.status === "active") {
  await updatePigBatch({ ...batch, status: "closed", updatedAt: now });
}
```

This is a practical product rule:

- zero after sale means sold out
- zero after loss means closed

## Tradeoff

The current implementation updates the selected batch after save. If an edit moves an old sale from one batch to another, we may later want to recalculate lifecycle for both the old and new batch. That would be a good future hardening task.

## Testing

`tests/calculations.test.ts` includes:

```ts
test("batch lifecycle summary derives sold out status when no pigs remain", () => {
  ...
});
```

That protects the central lifecycle rule.

## Interview Talking Point

"I improved batch lifecycle handling by deriving status from actual sales and mortality records, then using that derivation consistently in list filters, detail views, and save flows."

## Verify It In The Code

- `getBatchLifecycleSummary` (`src/utils/calculations.ts:303-328`): a stored `closed` always wins; otherwise zero remaining derives `sold_out`; otherwise the stored status is kept.
- Remaining pigs come from `getBatchCurrentQuantity`, which clamps at zero (`calculations.ts:85-96`), so an oversold batch looks merely "sold out".
- Auto-status writes: `src/screens/transactions/SaleFormScreen.tsx:97-103` (`sold_out`) and `src/screens/transactions/MortalityFormScreen.tsx:72-78` (`closed`). Both fire only when the stored status is `active`, and nothing ever moves a batch back to `active`.
- Forms cap quantity by the current remaining count plus the quantity being edited (`SaleFormScreen.tsx:61-63`, `MortalityFormScreen.tsx:44-46`).
- Test: `tests/calculations.test.ts:295`.

## Exercises

1. **Goal:** find the one-way door.
   **Check:** sell all pigs (batch becomes `sold_out`), then edit that sale down by one pig; the stored status stays `sold_out` and the derived label keeps it, because the stored status is no longer `active`.
2. **Goal:** see order dependence.
   **Check:** a batch emptied by a final *loss* is `closed`, while the same batch emptied by a final *sale* is `sold_out`, even if most pigs were sold in both cases.
3. **Goal:** write the missing test.
   **Check:** a test asserts that a `closed` batch with pigs remaining still derives `closed`.

## Senior Review Notes

- Status is partly stored and partly derived; edits and deletes of sales or losses never re-derive it. Deriving status entirely (or re-deriving on every write for every affected batch) would remove the drift.
- The overdraw case is hidden by the clamp; the audit center (`src/utils/audit.ts:128`) exists precisely because of that.
