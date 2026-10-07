# Feature 02: Report Date Filters

## What This Feature Adds

Reports now support date ranges: all time, this month, last month, and a custom start/end range. This makes the Reports screen more useful because users can answer time-based questions like:

- How profitable was this month?
- What were last month's expenses?
- Which batches had activity in a selected period?

Main files:

- `src/utils/dates.ts`
- `src/components/DateRangeFilter.tsx`
- `src/screens/reports/ReportsScreen.tsx`
- `tests/dates.test.ts`

## Senior Engineer Rationale

The date filtering logic belongs in `src/utils/dates.ts`, not inside `ReportsScreen`. This keeps the screen readable and gives us a testable utility layer.

A common junior mistake is to build filtering inline inside a component. That works at first, but it becomes hard to test and reuse. Here, the component asks the utility for a range and then filters records with a shared helper.

## Date Range Model

In `src/utils/dates.ts`, date ranges are represented as:

```ts
export interface DateRange {
  startDate?: string;
  endDate?: string;
}
```

The dates are strings in `YYYY-MM-DD` format. This format sorts lexicographically in the same order as calendar dates, so comparisons like `dateString < range.startDate` work safely as long as inputs stay in that format.

## Presets

The report presets are:

```ts
export type DateRangePreset = "all_time" | "this_month" | "last_month" | "custom";
```

The helper `getDateRangeForPreset` converts the selected preset into actual boundaries:

```ts
export function getDateRangeForPreset(
  preset: DateRangePreset,
  customRange: DateRange = {},
  now = new Date()
): DateRange {
  if (preset === "this_month") {
    return getMonthDateRange(now);
  }
}
```

The optional `now` parameter makes testing easier. In tests, we can pass a fixed date like `2026-05-11` and verify that "this month" means May 1 to May 31.

## Filtering Records

The generic helper is:

```ts
export function filterByDateRange<T>(
  items: T[],
  getDate: (item: T) => string,
  range: DateRange
): T[] {
  if (!range.startDate && !range.endDate) {
    return items;
  }

  return items.filter((item) => isDateInRange(getDate(item), range));
}
```

This is a good generic design. It does not know about sales, expenses, batches, or feed. The caller tells it how to get the date from each record.

Examples:

```ts
const filteredSales = filterByDateRange(sales, (sale) => sale.saleDate, activeRange);
const filteredExpenses = filterByDateRange(expenses, (expense) => expense.expenseDate, activeRange);
```

## UI Component

`src/components/DateRangeFilter.tsx` renders the controls:

```tsx
<AppSelect
  label="Report range"
  selectedValue={preset}
  onValueChange={(value) => onPresetChange(value as DateRangePreset)}
  options={presetOptions}
/>
```

When the user chooses `custom`, the component also shows two date inputs.

This component is reusable. If Dashboard later needs date filtering, we can reuse the same control there.

## Report Screen Integration

`ReportsScreen` keeps local UI state:

```ts
const [rangePreset, setRangePreset] = useState<DateRangePreset>("all_time");
const [customStartDate, setCustomStartDate] = useState("");
const [customEndDate, setCustomEndDate] = useState("");
```

Then it filters each entity by its date field:

```ts
const filteredFeedPurchases = filterByDateRange(feedPurchases, (purchase) => purchase.purchaseDate, activeRange);
const filteredSales = filterByDateRange(sales, (sale) => sale.saleDate, activeRange);
```

## Important Tradeoff

Batch performance uses all feed purchases to estimate feed unit cost, but filters feed usage by the report date range. This is intentional: if feed was purchased last month and used this month, this month's usage still needs an estimated cost. Otherwise the report would show feed usage with zero cost just because the purchase happened outside the selected period.

## Testing

`tests/dates.test.ts` covers:

- this-month boundaries
- last-month boundaries
- custom ranges
- inclusive filtering

## Interview Talking Point

"I extracted date-range logic into reusable utilities and kept the Reports screen focused on composing filtered datasets. This makes the feature easier to test and easier to reuse later."

## Verify It In The Code

- Presets and range math: `getMonthDateRange` and `getDateRangeForPreset` in `src/utils/dates.ts:59-86`; `this_month` and `last_month` are computed in local time with `date-fns` `format`.
- Filtering: `isDateInRange` compares `YYYY-MM-DD` **strings** (`dates.ts:88-102`), which is correct only because stored dates match the ISO pattern; `filterByDateRange` returns the original array when both bounds are empty (`dates.ts:104-114`).
- Custom ranges are trimmed but **not validated** (`dates.ts:78-83`): a typed `2026-1-5` is compared as a string.
- Reports wiring: `src/screens/reports/ReportsScreen.tsx:38-47` filters all six collections, and line 67 builds feed inventory from the *filtered* purchases and usages.
- Tests: `tests/dates.test.ts:11` (presets) and `:24` (custom, inclusive bounds).

## Exercises

1. **Goal:** confirm inclusive bounds.
   **Check:** a sale dated exactly on the custom end date appears in the report; one dated the next day does not.
2. **Goal:** find the period-inventory trap.
   **Check:** buy feed in the previous month and use it this month; with "This Month" selected, the Reports feed inventory shows that feed as negative, because the purchase was filtered out.
3. **Goal:** reject bad custom input.
   **Check:** after adding `isValidISODateString` to the custom range, typing `2026-1-5` shows an error instead of silently filtering.

## Senior Review Notes

- Inventory is a balance, not a flow; filtering purchases and usages by period (`ReportsScreen.tsx:67`) produces remaining quantities that are not real. Either compute inventory all-time or label it "net movement in period".
- A start date after the end date silently returns nothing; there is no message.
