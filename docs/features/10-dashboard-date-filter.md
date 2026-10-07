# Feature 10: Dashboard Date Filter

## What This Feature Adds

Dashboard now has the same date-range filtering model as Reports. Users can switch the overview between all-time, this month, last month, and custom date ranges.

Main files:

- `src/screens/DashboardScreen.tsx`
- `src/components/DateRangeFilter.tsx`
- `src/utils/dates.ts`

## Senior Engineer Rationale

Dashboard is the first screen a user sees, so it should answer both "How is the business doing overall?" and "How is the business doing for the period I care about?"

We already built date-range helpers for Reports, so the correct engineering choice was reuse. We do not want a second version of month-filtering logic inside Dashboard.

## State Added To Dashboard

`DashboardScreen` now keeps three small pieces of UI state:

```ts
const [rangePreset, setRangePreset] = useState<DateRangePreset>("all_time");
const [customStartDate, setCustomStartDate] = useState("");
const [customEndDate, setCustomEndDate] = useState("");
```

The preset controls the normal options. The start/end fields only matter when the preset is `custom`.

## Turning UI State Into A Date Range

The screen calls:

```ts
const activeRange = getDateRangeForPreset(rangePreset, {
  startDate: customStartDate,
  endDate: customEndDate,
});
```

This is important because Dashboard does not know how to calculate "this month" or "last month." That logic belongs to `src/utils/dates.ts`.

## Filtering The Data

Each record type has a different date field:

```ts
const filteredSales = filterByDateRange(sales, (sale) => sale.saleDate, activeRange);
const filteredExpenses = filterByDateRange(expenses, (expense) => expense.expenseDate, activeRange);
const filteredFeedPurchases = filterByDateRange(feedPurchases, (purchase) => purchase.purchaseDate, activeRange);
```

This generic helper is reusable because the caller provides the date selector.

## What Is Filtered And What Is Not

The financial cards, chart, and recent activity use filtered data. Current active pigs still use all-time state because "current quantity" is a current operational number, not a period number.

This is a subtle product decision:

- Revenue this month should be filtered.
- Expenses this month should be filtered.
- Current active pigs should remain current.

## UI Wiring

The dashboard renders:

```tsx
<DateRangeFilter
  preset={rangePreset}
  onPresetChange={setRangePreset}
  startDate={customStartDate}
  endDate={customEndDate}
  onStartDateChange={setCustomStartDate}
  onEndDateChange={setCustomEndDate}
/>
```

This keeps the control reusable and avoids duplicating date picker markup.

## Interview Talking Point

"I reused the date-range utilities and DateRangeFilter component from Reports, then applied them to Dashboard financial summaries and recent activity. I intentionally left current pig counts unfiltered because they represent present inventory, not period activity."

## Verify It In The Code

- Range: `src/screens/DashboardScreen.tsx:53` calls `getDateRangeForPreset`, then lines 57-62 filter all six collections with `filterByDateRange` (`src/utils/dates.ts:104-114`).
- Batches are filtered by **purchase date** (`DashboardScreen.tsx:57`), so pig purchase cost in a period counts only batches bought in that period.
- Feed warnings are computed from **unfiltered** purchases and usages (`DashboardScreen.tsx:70-71`), consistent with the "current state stays current" rule above.
- No test covers the dashboard; the range helpers are covered by `tests/dates.test.ts`.

## Exercises

1. **Goal:** reconcile the period numbers.
   **Check:** choose "This Month" with a batch bought last month and sold this month; revenue includes the sale, pig cost excludes the batch, so the period profit is higher than that batch's real profit. Write one sentence for the UI explaining this.
2. **Goal:** extract the filtering.
   **Check:** a pure `filterBackupByRange(data, range)` helper in `src/utils/dates.ts` replaces the six inline calls on both Dashboard and Reports, with one `node --test` case.

## Senior Review Notes

- Dashboard (`DashboardScreen.tsx:57-62`) and Reports (`src/screens/reports/ReportsScreen.tsx:42-47`) duplicate the same six filter calls; they will drift.
- Period profit mixes sale-date revenue with purchase-date pig cost; that is a product decision worth labelling on screen.
