# Feature 05: Stronger Backup Import Validation

## What This Feature Adds

Backup import now validates the full shape of imported data with Zod before writing it into AsyncStorage. Previously, import only checked that the top-level keys were arrays. That meant a malformed sale, batch, or expense could still be imported.

Main files:

- `src/utils/validation.ts`
- `src/context/AppDataContext.tsx`
- `tests/validation.test.ts`

## Senior Engineer Rationale

Settings allows users to paste JSON and restore it into the app. That is powerful, but it is also risky. Any time user-provided data crosses into storage, we should validate it.

TypeScript cannot protect us here because pasted JSON arrives at runtime. This is exactly where Zod is useful.

## Before

The old import parser checked only top-level arrays:

```ts
if (!Array.isArray(parsed[key])) {
  throw new Error(`Backup JSON is missing ${key}`);
}
```

That catches missing arrays, but not invalid records inside those arrays.

For example, this could slip through:

```json
{
  "sales": [
    {
      "quantitySold": 0
    }
  ]
}
```

## After

`src/utils/validation.ts` now exports `backupDataSchema`:

```ts
export const backupDataSchema = z.object({
  pigBatches: z.array(pigBatchRecordSchema),
  feedPurchases: z.array(feedPurchaseRecordSchema),
  feedUsages: z.array(feedUsageRecordSchema),
  expenses: z.array(expenseRecordSchema),
  sales: z.array(saleRecordSchema),
  mortalityRecords: z.array(mortalityRecordBackupSchema),
});
```

Each persisted record schema includes:

- form-level fields
- `id`
- `createdAt`
- `updatedAt`

For sales, the backup schema requires `totalRevenue` because persisted sales always store the calculated or fixed total.

## Context Integration

`AppDataContext.tsx` now parses backup JSON like this:

```ts
function parseBackupJson(json: string): BackupData {
  return backupDataSchema.parse(JSON.parse(json));
}
```

This is intentionally tiny. The context does not need to know every validation rule. It delegates that responsibility to the validation module.

## Why This Is Good Architecture

The validation module becomes the gatekeeper for data shape. Forms use it for input validation, and backup import uses it for persisted data validation. This keeps validation logic centralized.

## Testing

`tests/validation.test.ts` now checks that sample data passes backup validation and malformed data fails:

```ts
const invalidResult = backupDataSchema.safeParse({
  ...sampleData,
  sales: [
    {
      ...sampleData.sales[0],
      quantitySold: 0,
    },
  ],
});
```

This test protects an important rule: a sale cannot have zero pigs sold.

## Interview Talking Point

"Because backup restore accepts raw JSON, I added runtime validation with Zod before writing imported data into local storage. TypeScript helps during development, but Zod protects runtime boundaries."

## Verify It In The Code

- `backupDataSchema` (`src/utils/validation.ts:174-181`) validates all six collections and is checked against the TypeScript model with `satisfies z.ZodType<BackupData>`.
- Record schemas add `id`, `createdAt`, `updatedAt` via `persistedMetadataSchema.merge` (`validation.ts:122-131`); sales use a separate record schema that requires a stored `totalRevenue` (`validation.ts:132-171`).
- Import path: `parseBackupJson` (`src/context/AppDataContext.tsx:77-79`) then `storageImportAllData`, `markAppInitialized`, `applyData` (`AppDataContext.tsx:227-232`). Zod throws on the first invalid record, so nothing is written for an invalid backup.
- Test: `tests/validation.test.ts:204`.

## Exercises

1. **Goal:** prove all-or-nothing on shape errors.
   **Check:** import a backup whose last sale has `quantitySold: 0`; the import fails and the existing data is unchanged.
2. **Goal:** find what shape validation cannot see.
   **Check:** import a backup where a feed usage references a `batchId` that does not exist; it is accepted, and the Data Quality screen (Feature 08) reports an orphan.

## Senior Review Notes

- Schema validation is per record. Duplicate ids, orphan `batchId`s and over-sold batches pass import; `auditDataQuality` (`src/utils/audit.ts:240`) can detect them but is not run on import.
- For `by_weight` sales the record schema checks that weight and price are present but not that `totalRevenue` equals weight times price, so a hand-edited backup can carry inconsistent revenue.
- The import writes six AsyncStorage keys one after another; an app kill part-way leaves a mixed state. The storage layer has no transaction (`src/services/storageService.ts:33-35`).
