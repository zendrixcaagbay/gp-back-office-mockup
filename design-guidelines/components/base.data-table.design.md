# base.data-table.design.md — Tables

**Scope:** All list-of-records surfaces in Back Office V2.
**Wrapper:** `BaseDataTable` (`src/shared/components/base-data-table/BaseDataTable.vue`) — extends PrimeVue `DataTable`. **Never render raw PrimeVue `DataTable` in a page.**
**See also:** [base.design.md](../base.design.md) (tokens, layout) · [base.data-table-filters.design.md](./base.data-table-filters.design.md) · [base.data-table-actions.design.md](./base.data-table-actions.design.md) · [base.forms.design.md](./base.forms.design.md)

> The table is the **only list surface** with a `Base*` wrapper. Every primitive inside it — buttons, checkboxes, icons, badges, tags, inputs, toggles, selects, messages — must use the design system (PrimeVue + canonical tokens). No bespoke HTML styled to look like a system component.

---

## 1. Anatomy

`BaseDataTable` owns the table itself only. The filter bar, action column, records row, and pagination row are **siblings** rendered above or below the table by the page view — never inside a `#header` slot.

```
┌────────────────────────────────────────────────────────────┐
│ Filter bar (left, grows)        │ Action column (right)    │ ← sibling, above the table
│ BaseTableFilterBar              │ [Cols][↻][↓][Create New] │   (see filters & actions specs)
├────────────────────────────────────────────────────────────┤
│ BaseDataTable                                              │
│   • header row (sortable, sticky if scroll)                │
│   • body rows                                              │
│   • optional totals row — INSIDE the table, last row       │
├────────────────────────────────────────────────────────────┤
│ Records row     "Records: 184"                             │ ← sibling, below the table
├────────────────────────────────────────────────────────────┤
│ Pagination row  BaseDataTablePagination                    │ ← sibling, below records row
└────────────────────────────────────────────────────────────┘
```

**Three concepts, three rows — never collapsed:**

1. **Totals row** — *inside* the table, last row. Per-column aggregates. Empty cells where no aggregate applies. Only when the page has columns that carry totals.
2. **Records row** — *outside* the table, just below it. A small status line (`Records: N`).
3. **Pagination row** — *outside*, below the records row.

---

## 2. Visual Specification

### 2.1 Container

| Property | Value |
|---|---|
| Background       | `var(--c-surface)` |
| Border           | `1px solid var(--c-border)` |
| Radius           | `var(--radius-lg)` |
| Overflow         | `hidden` (so the radius clips children) |

### 2.2 Header row

| Property | Value |
|---|---|
| Background       | `var(--c-surface-2)` (**darker than the body**) |
| Text color       | `var(--c-text)` |
| Font size        | `12px` (`text-xs`) |
| Font weight      | `600` |
| Padding          | `10px 12px` |
| Bottom border    | `1px solid var(--c-border)` |
| White-space      | `nowrap` |
| User-select      | `none` |
| Sort icon        | Lucide `ChevronUp` / `ChevronDown` (`14px`) — color `var(--c-text-muted)`; sorted column uses `var(--c-primary)` |

### 2.3 Body row

| Property | Value |
|---|---|
| **Height (canonical)** | **`36px`** |
| Cell padding     | `10px 12px` |
| Text color       | `var(--c-text)` |
| Bottom border    | `1px solid var(--c-border)` (last row: `0`) |
| **Hover**        | Background `var(--c-surface-2)` (the secondary surface) |
| Selected row     | Background `var(--c-highlight-bg)`, text `var(--c-highlight-fg)` |
| Striped (opt-in) | Background `var(--c-surface-2)` on alt rows |

### 2.4 Numeric / amount cells

| Rule | Value |
|---|---|
| Alignment           | **Right-aligned** |
| Numeric variant     | `font-variant-numeric: tabular-nums` |
| Optional font       | `JetBrains Mono` for dense reports |
| Currency formatting | Use the column `type: 'currency'` — never hand-format |

#### Signed / Profit-Loss values

Columns that can hold both positive and negative values (Profit/Loss, Profitability, Net P&L, etc.) must color the value text:

| Value | Color |
|---|---|
| Positive or zero (≥ 0) | `var(--c-success)` |
| Negative (< 0)         | `var(--c-danger)` |

Color the text only — no background fill. Most commonly applied to Profit/Loss and Profitability columns.

### 2.5 Totals row

Last row inside the table, above the records row.

| Property | Value |
|---|---|
| Background    | `var(--c-surface-2)` |
| Font weight   | `600` |
| Top border    | `1px solid var(--c-border)` |
| Color         | `var(--c-text-muted)` for the label cell, `var(--c-text)` for the values |
| Alignment     | Inherits the column's alignment (numerics right-aligned) |

### 2.6 Records row

| Property | Value |
|---|---|
| Padding       | `10px 16px` |
| Font size     | `13px` (`text-sm`) |
| Color         | `var(--c-text-muted)` |
| Background    | `transparent` |
| Copy          | `Records: <N>` (i18n key: `global.labels.records`) |

### 2.7 Pagination row (BaseDataTablePagination)

Wraps PrimeVue `Paginator` (`src/shared/components/base-data-table/BaseDataTablePagination.vue`).

| Property | Value |
|---|---|
| Background        | `var(--c-surface-2)` |
| Top border        | `1px solid var(--c-border)` |
| Padding           | `10px 16px` |
| Page button size  | `28px × 28px`, radius `var(--radius-sm)` |
| Active page       | Background `var(--c-primary)`, text `var(--c-primary-contrast)`, weight `600` |
| Page-size options | App-wide set; do not override per-page |

State is server-driven: `first` (offset) + `rows` (page size) flow from the page composable. URLs sync via the composable, not by the paginator directly.

### 2.8 Column Structure Rules

| Rule | Specification |
|---|---|
| **Expand / collapse toggle** | Must be the **first column** — before all data columns. Use PrimeVue's built-in `expander` column prop. Never place it mid-table or at the end. |
| **Row-action column** | Must be **frozen at the right edge** (`:frozen="true"` + `align-frozen="right"`). Applies to any column holding per-row actions (Edit, View, Delete, Move, or any other action). Keeps buttons visible on horizontal scroll. |

---

## 3. Cell Content Rules

Use the column `type` for standard formats — **never hand-format in a slot**:

| `type` | Renders |
|---|---|
| `'badge'`    | PrimeVue `Tag`/`Badge` mapped via `badgeMap` |
| `'boolean'`  | Lucide `Check` / `X` icon, color via `--c-success` / `--c-text-subtle` |
| `'date'`     | Localized via `dayjs` |
| `'number'`   | Tabular numerics, right-aligned |
| `'currency'` | Tabular numerics, right-aligned, locale + currency symbol |

### 3.1 Status / State cells

Any column representing a status, state, or categorical label **must** render as a PrimeVue `Tag` — never as plain text. Use `type: 'badge'` on the column definition and provide a `badgeMap` that maps domain values to PrimeVue severity strings:

| Domain status | Severity | Token |
|---|---|---|
| Active, Approved, Success, Completed | `success` | `var(--c-success)` |
| Pending, Processing, In Progress     | `warn`    | `var(--c-warn)` |
| Inactive, Rejected, Failed, Cancelled | `danger` | `var(--c-danger)` |
| Unknown, Draft, Neutral              | `secondary` | `var(--c-text-muted)` |

### 3.2 Clickable / navigation cells

For domain cells (e.g. clickable IDs), use the `#cell:<field>` slot:

| Cell type | Color | Notes |
|---|---|---|
| Generic clickable ID (Bonus ID, Transaction ID, Ref No., etc.) | `var(--c-primary)` + `hover:underline` | Use `<a>` for page navigation, `<button>` for inspector / dialog |
| **Player ID** | `var(--p-amber-400)` dark / `var(--p-amber-500)` light + `hover:underline` | Amber accent reserved system-wide for player-scoped identifiers |

```vue
<!-- Generic link -->
<template #cell:bonusId="{ value }">
  <a class="text-primary hover:underline cursor-pointer">{{ value }}</a>
</template>

<!-- Player ID — amber accent -->
<template #cell:playerId="{ value }">
  <a class="text-amber-500 dark:text-amber-400 hover:underline cursor-pointer">{{ value }}</a>
</template>
```

Never make an entire row the only interaction path — always pair row click (if enabled) with a discrete cell-level link or a row action button.

### 3.3 Inline row actions

Use `#cell:<field>` for per-row action cells: icon-only PrimeVue `Button` (`text` variant, appropriate `severity`) with a Lucide icon (`14px`) and an `aria-label`. The containing column must always be frozen at the right edge (see §2.8).

`BaseDataTableCell` is the default renderer when a column has no slot override — handles text, numeric, currency, date, tag, and truncation-with-tooltip. Prefer it over hand-rolled cells; do not add presentational `<div>`s that duplicate its behavior.

---

## 4. States

| State | Rendering |
|---|---|
| **Loading**       | `loading-mode="skeleton"` (default) or `"spinner"` for narrow tables. `role="status"` + `aria-live="polite"`. |
| **Empty**         | `#empty` slot — centered Lucide icon (`24px`, `var(--c-text-subtle)`), localized title (`text-base`, `var(--c-text)`), description (`text-sm`, `var(--c-text-muted)`), and a primary CTA only if one exists for the page. |
| **Error (load)**  | PrimeVue `Message severity="error"` above the table; preserve any partial data already rendered. |
| **Row actions**   | Right-anchored column; freeze with `is-actions-column-frozen`. |
| **Bulk selection**| `BaseDataTableBulkActions` replaces the column-titles area when ≥ 1 row is selected. |

---

## 5. Bulk Actions (BaseDataTableBulkActions)

Source: `src/shared/components/base-data-table/BaseDataTableBulkActions.vue`.

- Appears in the table header area when rows are selected; replaces column titles with a count + bulk action buttons.
- Bulk actions must **also** be available as single-row actions — bulk is an acceleration, not the only path.
- Destructive bulk actions require a confirm dialog (see [base.dialogs.design.md](./base.dialogs.design.md)).
- Count copy: i18n key `global.labels.recordsSelected`.
- Clear the selection after a successful bulk operation.
- Surface per-row errors via toast — **do not aggregate** into one generic message.
- Don't hide the bar when `count === 0` — let the filter bar take that area back.

---

## 6. Row Inspector (BaseDataTableInspector)

Source: `src/shared/components/base-data-table/BaseDataTableInspector.vue`. Side/drawer panel anchored to a row.

- Use when the detail is **read-heavy and short** (transaction details, request details).
- For editable flows → use a `Dialog` (form) or navigate to a full page.
- Compose contents from PrimeVue primitives (`Card`, definition lists). Do not build a bespoke frame.
- Close on row change unless the page explicitly syncs selection.
- Don't duplicate the inspector with a parallel "view" dialog on the same page.

---

## 7. Column Visibility (BaseColumnVisibility)

Source: `src/shared/components/base-column-visibility/BaseColumnVisibility.vue`.

The **first** action in the action column ([base.data-table-actions.design.md](./base.data-table-actions.design.md)). Lets users show/hide and reorder columns; preferences persist per-user per-table via the shared `table-id`.

- Always set `table-id` on `BaseDataTable` so visibility/order persists. Never reuse the same `table-id` for two different tables.
- Always include a "Reset to default" action.
- Trigger: icon-only PrimeVue `Button` with `aria-label="Configure columns"` (i18n: `global.labels.configureColumns`).
- Don't prevent users from hiding any column — restore via reset.

---

## 8. Page Wiring

```vue
<template>
  <div class="flex items-center justify-between">
    <BaseTableFilterBar v-bind="filters" @applyFilter="..." />
    <DataTableActions @refresh="..." @export="..." @createNew="..." />
  </div>

  <BaseDataTable
    table-id="deposit-requests"
    :rows="rows"
    :columns="columns"
    loading-mode="skeleton"
  >
    <template #cell:playerId="{ value }">
      <a class="text-primary hover:underline">{{ value }}</a>
    </template>
    <template #empty>
      <EmptyState ... />
    </template>
  </BaseDataTable>

  <div class="px-4 py-2 text-sm text-muted-color">
    {{ t('global.labels.records', { n: total }) }}
  </div>

  <BaseDataTablePagination v-model:pagination="pagination" :total-records="total" />
</template>
```

---

## 9. Do / Don't

✅ Always set `table-id` so column visibility/order persists.
✅ Filter bar and action column are siblings **above** the table, sharing one row.
✅ Total row inside the table → records row → pagination row, in that order.
✅ Use column `type` for standard formats; use `#cell:<field>` only for domain cells.
✅ Row height `36px` — same as form fields, for visual consistency.
✅ Signed numeric columns (Profit/Loss, Profitability): negative `var(--c-danger)`, positive/zero `var(--c-success)`.
✅ Status / state columns always render as a PrimeVue `Tag` with the correct severity — never plain text.
✅ Expand / collapse toggle is always the **first column**.
✅ Row-action column (any per-row action) is always **frozen at the right edge**.
✅ Clickable IDs use `var(--c-primary)`; Player IDs use the amber accent (`var(--p-amber-500)` / `var(--p-amber-400)` dark).
❌ Don't render a raw PrimeVue `DataTable`.
❌ Don't host the filter bar or action column inside a `#header` slot — they are siblings.
❌ Don't put the records count in the action row above the table.
❌ Don't conflate the totals row with the records row.
❌ Don't add a custom "Load more" affordance — pagination is the sanctioned pattern.
❌ Don't introduce bespoke buttons, icons, checkboxes, or badges inside cells — use the design system.
❌ Don't use `BaseDataTable` for layout grids — it is semantic for records.
❌ Don't render status values as plain text — always use a `Tag`.
❌ Don't place the row-expander after data columns.
❌ Don't use the same color for Player IDs and generic clickable links.
