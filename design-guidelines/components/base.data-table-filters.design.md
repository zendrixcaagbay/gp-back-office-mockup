# base.data-table-filters.design.md — Filter Bar

**Scope:** The filter strip that sits above every list / report table.
**Primary component:** `BaseTableFilterBar` (`src/shared/components/base-table-filter/BaseTableFilterBar.vue`).
**Related:** `BaseTableFilterBarItem`, `BaseTableFilterMultiSelect`, `BaseTableFilter` (legacy panel form), `BaseDatePicker` (for `date-range` items).
**See also:** [base.design.md](../base.design.md) · [base.data-table.design.md](./base.data-table.design.md) · [base.data-table-actions.design.md](./base.data-table-actions.design.md) · [base.forms.design.md](./base.forms.design.md)

> The filter bar lives **above** `BaseDataTable` as a sibling — never inside a `#header` slot. It shares its row with the [action column](./base.data-table-actions.design.md): filter bar on the left, actions on the right.

---

## 1. Anatomy

```
┌─────────────────────────────────────────────────────────────────┐
│ ┌──────────────────────────────┐    ┌──────────────────────┐    │
│ │ BaseTableFilterBar           │    │ Action column        │    │
│ │  • chips for selected items  │    │ [Cols][↻][↓][CTA]    │    │
│ │  • [+ Add filter]   [Apply]  │    │                      │    │
│ │  • [Clear]                   │    │                      │    │
│ └──────────────────────────────┘    └──────────────────────┘    │
└─────────────────────────────────────────────────────────────────┘
       ↑ left, grows to fill                  ↑ right, shrinks
```

| Slot | Purpose |
|---|---|
| **Chip strip**       | One chip per item in `selectedFilters`. Each chip opens its editor popover. |
| **Add filter**       | PrimeVue `Button text` with Lucide `Plus` (`14px`) — opens the filter picker menu. |
| **Apply / Clear**    | Trailing actions; visible when there are unapplied changes. |
| **Refresh** *(opt)*  | Lives on the right edge of the bar when `has-refresh` is set; otherwise the page's [action column](./base.data-table-actions.design.md) owns refresh. |

---

## 2. Visual Specification

| Property | Value |
|---|---|
| Container background  | `var(--c-surface)` (transparent against the page is also valid) |
| Vertical padding      | `8px` |
| Horizontal padding    | `0` (the row's container handles outer padding) |
| Gap between chips     | `8px` |
| Row gap (wrap)        | `8px` |
| Chip background       | `var(--c-surface-2)` |
| Chip border           | `1px solid var(--c-border)` |
| Chip radius           | `999px` |
| Chip padding          | `3px 4px 3px 10px` |
| Chip font size        | `12px` |
| Chip text color       | `var(--c-text)` |
| Chip remove button    | `18px × 18px`, Lucide `X` (`12px`), color `var(--c-text-muted)` |
| Chip remove hover     | Background `var(--c-surface-3)`, color `var(--c-text)` |
| Apply button          | PrimeVue `Button` primary (see [base.design.md §3.2](../base.design.md)) |
| Clear button          | PrimeVue `Button text`, color `var(--c-text-muted)` |
| Bar height            | Variable; chips wrap to a second row on overflow (do not horizontally scroll) |

---

## 3. Filter Items

Each filter item is one of these types — declared in `filter-items` and rendered via `BaseTableFilterBarItem`.

| `type` | Editor | Example |
|---|---|---|
| `text`         | PrimeVue `InputText`, `36px` height (see [forms](./base.forms.design.md)) | Search by player ID |
| `select`       | PrimeVue `Select`                                     | Status: Pending / Approved / Rejected |
| `multi-select` | `BaseTableFilterMultiSelect` (PrimeVue `MultiSelect`) | Categories, currencies |
| `date-range`   | `BaseDatePicker` with presets                         | Created at: Last 7 days |

Item schemas live in `@/shared/types/base-table-filter.ts`.

```ts
const filterItems = [
  { key: 'status',     type: 'multi-select', label: t('filters.status'), options: statusOptions },
  { key: 'createdAt',  type: 'date-range',   label: t('filters.createdAt') },
  { key: 'playerId',   type: 'text',         label: t('filters.playerId') },
]
```

---

## 4. Bindings & Events

| Binding | Purpose |
|---|---|
| `v-model:selected-filters` | Filter keys the user has enabled (chip list). Toggling a chip on/off does **not** apply the filter. |
| `filter-items`             | All available filters for the table (label, type, option source). |
| `applied-filters`          | Read-only — currently applied values (drives the chip summary). |
| `has-refresh`              | Shows the refresh button on the right edge of the bar. Omit if the action column owns refresh. |

| Event | When |
|---|---|
| `@applyFilter(filters)` | User clicks **Apply** — the bar emits the diff for the page composable to apply. |
| `@clearFilter()`        | User clicks **Clear** — resets both `selectedFilters` and the server-side filters. |
| `@refresh()`            | User clicks the bar's refresh affordance (only when `has-refresh`). |

```vue
<BaseTableFilterBar
  v-model:selected-filters="selectedFilters"
  :filter-items="filterItems"
  :applied-filters="appliedFilters"
  has-refresh
  @applyFilter="handleApplyFilter"
  @clearFilter="handleClearFilter"
  @refresh="handleRefresh"
/>
```

---

## 5. Apply Semantics

- Filters are **applied on an explicit action** (the Apply button), not on every change. The `selectedFilters` model only tracks chip visibility.
- Apply emits the full filter set — the page composable diffs and re-fetches.
- Clear resets both the chip list and the applied filters in one operation.
- The composable is the source of truth for the URL; the bar does not write to the URL directly.

---

## 6. Date-Range Filter

Date-range filters **must** use `BaseDatePicker` (range mode, with presets). See [base.forms.design.md §6](./base.forms.design.md).

- Never compose two single-date pickers to fake a range.
- Default to a sane window (e.g. last 7 days) on heavy tables.
- Emits `DateRangeValue` (`startDate` / `endDate` ISO strings), not raw `Date` objects.

---

## 7. Legacy Panel Filter (`BaseTableFilter`)

Source: `src/shared/components/base-table-filter/BaseTableFilter.vue`.

Used by a small number of pages (e.g. Deposit Requests, Withdrawal Requests) that need a dense multi-field panel above the table instead of the chip-based inline bar.

- **New pages default to `BaseTableFilterBar`.** Migrating an existing `BaseTableFilter` usage is an ask-first change.
- When a page uses the panel form, it **replaces** `BaseTableFilterBar` entirely. The action column still renders on its own row directly above the table.
- Both patterns share i18n scopes and event names (`applyFilter`, `clearFilter`, `refresh`).
- **Never mix** `BaseTableFilter` and `BaseTableFilterBar` in the same page.

```
┌─────────────────────────────────────────────────────┐
│ Filter panel  (BaseTableFilter)                     │  ← bordered surface tile
├─────────────────────────────────────────────────────┤
│ Action column row (sibling, right-aligned)          │
└─────────────────────────────────────────────────────┘
```

---

## 8. States

| State | Rendering |
|---|---|
| **No filters selected** | Bar shows only the `+ Add filter` trigger; no chips. |
| **Filters selected, unapplied** | Chips visible; Apply enabled; Clear visible. |
| **Filters applied** | Chips visible with applied values; Apply disabled until further change; Clear visible. |
| **Loading options** | Each `select` / `multi-select` shows PrimeVue's loading state inside the editor; bar itself stays interactive. |
| **Error loading options** | Disable the affected chip; show a tooltip with the error; do **not** block the rest of the bar. |

---

## 9. Accessibility

- The bar is a `<form role="search">` so screen readers announce it as a search/filter region.
- Each chip is a labeled button: `aria-label="Edit <filter name>"` for the chip body; remove icon has `aria-label="Remove <filter name>"`.
- Apply / Clear / Refresh have explicit text labels (icon-only is allowed only with `aria-label`).
- All editors inherit field accessibility from [base.forms.design.md §9](./base.forms.design.md).

---

## 10. Do / Don't

✅ Always render the filter bar as a sibling **above** `BaseDataTable`, sharing its row with the action column.
✅ Filters are applied on Apply, not on every change.
✅ Use `BaseDatePicker` for any date-range filter; let presets drive common ranges.
✅ Cache filter options via a composable.
❌ Don't host the bar inside `BaseDataTable`'s `#header` slot — it is a sibling.
❌ Don't render standalone filter controls outside the bar on list pages.
❌ Don't show applied-filter chips in two places simultaneously.
❌ Don't mix `BaseTableFilter` and `BaseTableFilterBar` on the same page.
❌ Don't auto-apply on every keystroke or change — Apply is explicit.
❌ Don't horizontally scroll the bar; let chips wrap.
