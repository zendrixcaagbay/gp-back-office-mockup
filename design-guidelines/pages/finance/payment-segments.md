# Payment Segments

**Route:** `/payment-segments` (`PaymentSegments`)
**Layout:** `LayoutDefault`
**View:** `src/features/payment-segments/PaymentSegmentsView.vue`
**References:** [base.design.md](../../base.design.md), [base.data-table.design.md](../../components/base.data-table.design.md), [base.data-table-filters.design.md](../../components/base.data-table-filters.design.md), [base.data-table-actions.design.md](../../components/base.data-table-actions.design.md), [list-page pattern](../_patterns/list-page.md), [LayoutDefault](../../components/LayoutDefault.md)

Lists the configured payment segments. Placeholder at scaffold time — follows the same list pattern as every other table page once populated.

## Layout

Standard list page: page heading, a row above the table that holds `BaseTableFilterBar` (left) and the action column (right), then `BaseDataTable`, then records row, then pagination row. The filter bar and action column are siblings of `BaseDataTable` — not hosted in a `#header` slot on the table.

## Composition

| Region | Component |
|---|---|
| Page heading | `<h1>` with `text-2xl font-bold` |
| Filter bar | `BaseTableFilterBar` — see [base.data-table-filters.design.md](../../base.data-table-filters.design.md) |
| Page-level actions | PrimeVue `Button` — Column settings, Refresh, Export, Create segment ([base.data-table-actions.design.md](../../base.data-table-actions.design.md)) |
| Table | `BaseDataTable` — see [base.data-table.design.md](../../base.data-table.design.md) |
| Records row | Below the table — `Records: N` |
| Pagination | Below the records row — `BaseDataTablePagination` |

## States

| State | Rendering |
|---|---|
| Loading | `BaseDataTable loading-mode="skeleton"` |
| Empty | `#empty` slot — localized neutral copy with a Create segment CTA |
| Error | PrimeVue `Message severity="error"` above the table |

## Do / Don't

✅ Reuse `BaseDataTable` and `BaseTableFilterBar` — no bespoke list UI.
❌ Don't invent a separate "segments grid" layout.
