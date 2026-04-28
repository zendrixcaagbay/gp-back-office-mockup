# base.data-table-actions.design.md — Action Column

**Scope:** The page-level action group rendered above every list / report table.
**Primitive:** PrimeVue `Button` (filled / `text` variants) — no `Base*` wrapper.
**Component used inside:** `BaseColumnVisibility` (`src/shared/components/base-column-visibility/BaseColumnVisibility.vue`) for the Column settings action.
**See also:** [base.design.md §3.2 Buttons](../base.design.md) · [base.data-table.design.md](./base.data-table.design.md) · [base.data-table-filters.design.md](./base.data-table-filters.design.md)

> The action column lives in the same row as [BaseTableFilterBar](./base.data-table-filters.design.md), **above** `BaseDataTable`, as a sibling — never inside a `#header` slot. Filter bar on the left (grows), action column on the right (shrinks).

---

## 1. Anatomy & Canonical Order

```
┌─────────────────────────────────────────────────────────────────┐
│ Filter bar (grows)              │  Action column (right)        │
│                                 │  ┌────┬────┬────┬───────────┐ │
│                                 │  │ ⚙  │ ↻  │ ↓  │ + Create  │ │
│                                 │  └────┴────┴────┴───────────┘ │
│                                 │   Cols  Refr Exp   CTA        │
└─────────────────────────────────────────────────────────────────┘
```

The actions appear in this fixed order, **left to right**:

| # | Action | Component | Icon (Lucide) | Variant | Shows |
|---|---|---|---|---|---|
| 1 | **Column settings** | `BaseColumnVisibility`        | `Settings2` (or `Columns3`) | `Button text icon-only` | When the table has > 0 user-toggleable columns |
| 2 | **Refresh**         | PrimeVue `Button`             | `RefreshCw`                 | `Button text icon-only` | Always (unless the filter bar already owns refresh via `has-refresh`) |
| 3 | **Export**          | PrimeVue `Button`             | `Download`                  | `Button text icon-only` | When the page has an export endpoint |
| 4 | **Create New / primary CTA** | PrimeVue `Button`    | `Plus`                      | `Button` (primary, filled) | When the page supports creating a record |

**Rules:**

- Omit any action that does not apply — never render a disabled placeholder for "completeness".
- **Never re-order.** If a page needs a new action, propose an addition to this spec first; do not invent ad-hoc actions in the row.
- **Never** put the records count, totals, or filter chips here.
- Bulk actions live on the table itself (`BaseDataTableBulkActions`) — not in this row.

---

## 2. Visual Specification

### 2.1 Container

| Property | Value |
|---|---|
| Display       | `flex` |
| Align items   | `center` |
| Gap           | `8px` (between buttons) |
| Justify       | `flex-end` (right-anchored within the row) |

### 2.2 Icon-only buttons (Column settings, Refresh, Export)

| Property | Value |
|---|---|
| Width × Height  | `36px × 36px` |
| Padding         | `0` |
| Background      | `transparent` (PrimeVue `text` variant) |
| Hover           | `var(--c-surface-2)` |
| Active          | `var(--c-surface-3)` |
| Border radius   | `var(--radius-md)` |
| Icon size       | `14px` (Lucide) |
| Icon color      | `var(--c-text)` |
| `aria-label`    | **Required** — see §4 for the canonical labels |

### 2.3 Primary CTA (Create New)

Inherits the **Primary** button variant from [base.design.md §3.2](../base.design.md):

| Property | Value |
|---|---|
| Padding         | `10px 20px` |
| Height          | `36px` (matches icon-only buttons) |
| Background      | `var(--c-primary)` |
| Text color      | `var(--c-primary-contrast)` |
| Border          | `1px solid var(--c-primary)` |
| Font size       | `14px` |
| Font weight     | `600` (semi-bold) |
| **Icon gap**    | `5px` |
| **Icon size**   | `14px` (Lucide `Plus`) |
| Border radius   | `var(--radius-md)` |
| Hover           | `var(--c-primary-hover)` |
| Active          | `var(--c-primary-active)` |
| Focus ring      | `2px solid var(--c-focus-ring)`, `2px` offset |

The label is page-specific and localized (e.g. `Create segment`, `New player`, `Add bonus`). Sentence case, no trailing punctuation.

---

## 3. Action Behavior

| Action | Behavior |
|---|---|
| **Column settings** | Opens the `BaseColumnVisibility` menu — show/hide and reorder columns. Always include "Reset to default". State persists via the table's `table-id`. |
| **Refresh**         | Re-fetches the current page of data with current filters. Shows a `loading` state on the button while in flight. Does **not** reset filters or pagination. |
| **Export**          | Triggers a server-side export of the current filtered query. Shows a toast on completion (success / error). Disable while in flight. |
| **Create New**      | Opens the create dialog (`Dialog`, width per [base.dialogs.design.md](./base.dialogs.design.md)) or navigates to a create route — never inline. |

---

## 4. Accessibility

Icon-only buttons **must** carry an `aria-label`. Canonical labels (i18n keys):

| Action | i18n key | English |
|---|---|---|
| Column settings | `global.labels.configureColumns` | "Configure columns" |
| Refresh         | `global.labels.refresh`           | "Refresh" |
| Export          | `global.labels.export`            | "Export" |
| Create New      | (page-specific)                   | (page-specific) |

- Tooltip: PrimeVue `v-tooltip` with the same label, `position="bottom"`.
- Disabled buttons retain `aria-label`; they do not show a tooltip.
- Keyboard: each button is in the natural Tab order, after the filter bar.

---

## 5. Loading & Disabled States

| Action | Loading | Disabled when |
|---|---|---|
| Column settings | n/a (instant) | Always available (even during fetch) |
| Refresh         | Spinner replaces icon; `aria-busy="true"` | A fetch is already in flight |
| Export          | Spinner replaces icon; `aria-busy="true"` | A previous export is in flight |
| Create New      | Spinner shown only if the click triggers an immediate navigation/dialog network call | User lacks permission |

Disabled visuals use PrimeVue defaults (`opacity: 0.55; cursor: not-allowed`).

---

## 6. Permissions

- Hide the **Create New** button when the user lacks create permission — do not show it disabled.
- Hide **Export** when the user lacks export permission.
- **Refresh** and **Column settings** are always available to anyone who can see the page.

---

## 7. Implementation Sketch

```vue
<template>
  <div class="flex items-center justify-between gap-4">
    <BaseTableFilterBar v-bind="filterProps" @applyFilter="..." @clearFilter="..." />

    <div class="flex items-center gap-2">
      <BaseColumnVisibility :table-id="tableId" />

      <Button
        text
        :loading="isFetching"
        :aria-label="t('global.labels.refresh')"
        v-tooltip.bottom="t('global.labels.refresh')"
        @click="handleRefresh"
      >
        <LucideRefreshCw :size="14" />
      </Button>

      <Button
        v-if="canExport"
        text
        :loading="isExporting"
        :aria-label="t('global.labels.export')"
        v-tooltip.bottom="t('global.labels.export')"
        @click="handleExport"
      >
        <LucideDownload :size="14" />
      </Button>

      <Button
        v-if="canCreate"
        @click="openCreateDialog"
      >
        <LucidePlus :size="14" />
        {{ t('paymentSegments.createNew') }}
      </Button>
    </div>
  </div>
</template>
```

---

## 8. Do / Don't

✅ Render in the canonical order: **Column settings → Refresh → Export → Create New**.
✅ Right-anchored within the row, sharing it with the filter bar.
✅ Icon-only buttons are PrimeVue `Button text` with Lucide icons (`14px`).
✅ Create New is a primary CTA — `10px 20px` padding, `14px` semi-bold, icon gap `5px`.
✅ Icon-only buttons carry `aria-label` and a matching tooltip.
✅ Hide actions the user cannot perform; do not show them disabled.
❌ Don't put the records count, totals, or filter chips here.
❌ Don't add bespoke actions without updating this spec.
❌ Don't host this row inside `BaseDataTable`'s `#header` slot — it is a sibling.
❌ Don't reorder the canonical four; reordering is the smell that the spec needs an update.
❌ Don't use Refresh to reset filters or pagination — it re-fetches with current state.
