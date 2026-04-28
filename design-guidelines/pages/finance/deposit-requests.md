# Deposit Requests

**Route:** `/deposit-requests` (`DepositRequests`)
**Layout:** `LayoutDefault`
**View:** `src/features/deposit-requests/DepositRequestsView.vue`
**References:** [base.design.md](../../base.design.md), [base.data-table.design.md](../../components/base.data-table.design.md), [base.data-table-filters.design.md](../../components/base.data-table-filters.design.md) (legacy panel form), [base.data-table-actions.design.md](../../components/base.data-table-actions.design.md), [base.dialogs.design.md](../../components/base.dialogs.design.md), [list-page pattern](../_patterns/list-page.md)

Operational list of pending deposits. Operators process requests (approve / reject), view transaction details, and send SMS notifications.

## Layout

Dedicated full-panel filter on top, followed by the table. Three dialogs overlay the page when invoked.

```
┌────────────────────────────────────────────────────┐
│ Filter panel  (DepositRequestsFilter)              │  bordered surface tile
├────────────────────────────────────────────────────┤
│ Action column row (right-aligned, above the table) │  sibling of BaseDataTable
│   [Column settings] [Refresh] [Export]             │
├────────────────────────────────────────────────────┤
│ BaseDataTable                                      │
│  • columns + row actions                           │
│  • totals row (monetary aggregates, inside table)  │
├────────────────────────────────────────────────────┤
│ Records row                                        │  sibling, below the table
├────────────────────────────────────────────────────┤
│ Pagination row                                     │  sibling, below records row
└────────────────────────────────────────────────────┘
```

When the page uses the full-panel filter, it replaces `BaseTableFilterBar` — the action column still sits above the table on its own row. The filter panel, action column, records row, and pagination row are all siblings of `BaseDataTable`, not nested inside it.

## Composition

| Region | Component |
|---|---|
| Filter panel surface | `<div class="border-surface bg-surface-0 dark:bg-surface-900 rounded-lg border p-3">` hosting `DepositRequestsFilter` (page-local, built on `BaseTableFilter`) |
| Table | `DepositRequestsTable` (page-local, wraps `BaseDataTable`) |
| Page-level actions | PrimeVue `Button` — Column settings, Refresh, Export; bulk process shown when rows are selected |
| Row status | PrimeVue `Tag` (`severity` maps to status) |
| Row actions | PrimeVue `Button` (`text`, `severity="info"`) with PrimeIcons |
| Process dialog | `DepositRequestsProcessDialog` (PrimeVue `Dialog`) |
| View details dialog | `DepositRequestsViewDialog` (PrimeVue `Dialog`) |
| SMS dialog | `DepositRequestsSmsDialog` (PrimeVue `Dialog`) |
| Toasts | `BaseToast` triggered via `useToast()` |

## States

| State | Rendering |
|---|---|
| Loading | `BaseDataTable loading-mode="skeleton"` |
| Empty | `#empty` slot — localized "no data" |
| Processing | Per-row `loading` indicator on the action button; row remains visible |
| No permission | Row action buttons hidden for read-only users |
| Bulk selection | `BaseDataTableBulkActions` in the header area with count + bulk process button |
| Success | `BaseToast` with `severity="success"` |
| Error | `BaseToast` with `severity="error"` |

## Do / Don't

✅ Use PrimeVue `Tag` for status and PrimeVue `Button` for all row actions — never custom controls.
✅ Route destructive confirmations through `BaseConfirmDialog`.
❌ Don't display the records count in the table header.
❌ Don't add new dialog types — reuse the three page dialogs.
