# List / Report Page Pattern

**Applies to:** every routed page whose primary content is a list of records — finance pages (Deposit Requests, Withdrawal Requests, Payment Segments, Mgate, Komp, Game Credit), player management lists, **all report pages** under Sportsbook / Casino / Financial / VIP Program / Standalone.

**References:**
- [base.design.md](../../base.design.md) — tokens, layout shell, buttons
- [base.data-table.design.md](../../components/base.data-table.design.md) — table anatomy, cells, totals/records/pagination, bulk actions, inspector, column visibility
- [base.data-table-filters.design.md](../../components/base.data-table-filters.design.md) — `BaseTableFilterBar` and the legacy panel filter
- [base.data-table-actions.design.md](../../components/base.data-table-actions.design.md) — action column above the table
- [base.forms.design.md](../../components/base.forms.design.md) — form fields used in filter editors and dialogs
- [base.dialogs.design.md](../../components/base.dialogs.design.md) — confirms and create/edit dialogs
- [LayoutDefault](../../components/LayoutDefault.md) — page shell

This is a **pattern**, not a page. Individual page specs under `design-guidelines/pages/<module>/<page>.md` reference this file and then only describe what is unique to that page: columns, filter items, row actions, dialogs, aggregates.

---

## 1. Layout shell

Every list/report page renders inside [LayoutDefault](../../components/LayoutDefault.md). Sidebar is full-height on the left; appbar starts to the right of the sidebar and shares its top edge. Breadcrumb sits directly under the appbar and **flows into** the page content with no border between them. The page body lives inside `<router-view />` below the breadcrumb.

```
┌── Sidebar ─┬── Appbar ──────────────────────────────────── ┐
│            ├── Breadcrumb ──────────────────────────────── │
│            │                                               │
│            │   <router-view />  (p-6)                      │
│            │     └─ list page body (this pattern, §2)      │
│            │                                               │
└────────────┴───────────────────────────────────────────────┘
```

Rules inherited from [base.design.md §2](../../base.design.md):

- Breadcrumb is set per-page via `useBreadcrumb().setPageItems(...)` — never rendered inside the view.
- Page content goes directly inside `<router-view />`; no extra page-level header wrapper, no extra sidebar.
- The sidebar is not tucked under the appbar. Don't redraw the shell with the appbar spanning full viewport width.
- No border between the breadcrumb and the page content.

---

## 2. Page body composition

The filter bar, action column, records row, and pagination row are **siblings** of `BaseDataTable` — rendered above or below it by the view. They are not passed into a `#header` slot on the table. `BaseDataTable` owns only its own rows (body + optional totals row).

In vertical order, a list/report page body is exactly these regions — nothing else:

```
┌────────────────────────────────────────────────────────────┐
│ (optional) Filter panel                                     │ ← opt-in; replaces the inline filter bar
├────────────────────────────────────────────────────────────┤
│ Filter + action row     (sibling of BaseDataTable)          │
│   ├── BaseTableFilterBar                   (left, grows)    │
│   └── Action column                        (right-aligned)  │
│       [Column settings] [Refresh] [Export] [Create New]     │
├────────────────────────────────────────────────────────────┤
│ BaseDataTable                                               │
│   • rows (skeleton / empty / data) — row height 36px        │
│   • (optional) totals row — inside the table, last row      │
├────────────────────────────────────────────────────────────┤
│ Records row             (sibling, `Records: N`)             │
├────────────────────────────────────────────────────────────┤
│ Pagination row          (sibling, BaseDataTablePagination)  │
└────────────────────────────────────────────────────────────┘
```

### 2.1 Filter placement — choose one

- **Inline filter bar (default).** [BaseTableFilterBar](../../base.data-table-filters.design.md) sits in the filter + action row above the table, on the left. Action column sits on the right of the same row. Use this for most reports.
- **Full-panel filter (opt-in).** A bordered surface tile above the filter + action row, hosting a page-local filter built on the legacy `BaseTableFilter` (see [base.data-table-filters.design.md §7](../../base.data-table-filters.design.md)). Replaces `BaseTableFilterBar` — the action column still renders on its own row directly above the table. Use only when the page needs a dense multi-field panel (e.g. Deposit Requests). **Never render both filter modes on the same page.**

### 2.2 Action column — canonical order and source

See [base.data-table-actions.design.md](../../base.data-table-actions.design.md). Right-aligned in the row directly above `BaseDataTable`. Order is fixed:

1. **Column settings** — `BaseColumnVisibility`
2. **Refresh** — PrimeVue `Button text` with Lucide `RefreshCw`
3. **Export** — PrimeVue `Button text` with Lucide `Download`
4. **Create New / primary CTA** — PrimeVue `Button` (filled, page-specific label)

Omit any action that does not apply. Never re-order, never add bespoke actions here.

### 2.3 Records row and pagination row

Both live **outside** the table, in that order:

- **Records row** — `Records: N`. Small status line. Never in the action row above the table.
- **Pagination row** — `BaseDataTablePagination`.

Three concepts, three rows — never collapsed. See [base.data-table.design.md](../../base.data-table.design.md) for the full rule.

---

## 3. States (inherited defaults)

Unless the page spec overrides a row, these are the defaults:

| State | Rendering |
|---|---|
| **Loading** | `BaseDataTable loading-mode="skeleton"` |
| **Empty** | `#empty` slot — localized neutral copy with a Lucide icon; include the primary CTA only if one exists for the page |
| **Error (load)** | PrimeVue `Message severity="error"` above the table |
| **Bulk selection** | `BaseDataTableBulkActions` on the filter + action row when rows are selected |
| **Success / error toasts** | `BaseToast` via `useToast()` |

---

## 4. Styling — design system only

- **No hardcoded values.** All colors, spacing, radii, typography come from canonical tokens (`--c-*`, `--p-*`, `--s-*`, `--radius-*`, `--shadow-*`) and Tailwind utilities that map to them. See [base.design.md §1](../../base.design.md).
- **No bespoke primitives.** Every cell control — buttons, checkboxes, icons, tags, badges, inputs, switches, messages, spinners — must be a PrimeVue component or a `Base*` wrapper listed in [COMPONENTS.md](../../../COMPONENTS.md). No `<div>`s styled to look like a `Tag`.
- **Cell formatting** uses the column `type` (`'badge' | 'boolean' | 'date' | 'number' | 'currency'`). Never hand-format in a slot.
- **Icons:** Lucide only.
- **Row height:** `36px` — same as form fields and default buttons.

---

## 5. Screenshot handling

When a screenshot or mock is attached for a list/report page:

1. Reproduce **element positions, grouping, order, density, hierarchy** exactly.
2. Do **not** reproduce colors, fonts, paddings, or shadows from the image. Map each value to a canonical token or Tailwind utility.
3. Map each element to a canonical component from [COMPONENTS.md](../../../COMPONENTS.md).
4. If the screenshot shows something the system cannot express, flag it and propose a system addition — do not improvise.

This mirrors [base.design.md §7](../../base.design.md) and [CLAUDE.md §2.5](../../../CLAUDE.md).

---

## 6. What a page spec under this pattern must declare

A page spec that inherits this pattern should be **short**. It only needs:

- **Route / Layout / View** header block.
- **References** — must include this pattern file plus any page-specific components (dialogs, page-local filters).
- **Filter choice** — inline filter bar (default) or full-panel filter. If full-panel, name the page-local filter component.
- **Columns** — list with `type` where applicable.
- **Row actions** — if any.
- **Action column** — which of Column settings / Refresh / Export / Create New apply, and the Create New label.
- **Totals row** — which columns aggregate, or "none".
- **Dialogs / toasts** — if any.
- **State overrides** — only if the page departs from §3 defaults.

Everything not listed above is inherited from this pattern; do not restate it.

---

## 7. Do / Don't

✅ Every list/report page uses this pattern. New report pages are one short spec that references this file.
✅ Filter bar and action column sit above the table as siblings, sharing one row.
✅ Action column follows the fixed order: Column settings → Refresh → Export → Create New.
✅ Records row and pagination row are always outside the table, in that order.
✅ Row height is `36px` — matches form fields and buttons.
❌ Don't put the records count in the action row above the table.
❌ Don't host the filter bar or action column inside a `#header` slot on `BaseDataTable` — they are siblings.
❌ Don't fork `BaseDataTable` or `BaseTableFilterBar` for a "slightly different" report — extend the pattern here instead.
❌ Don't hand-format currency, dates, or booleans in cell slots — use the column `type`.
❌ Don't render a page-local sidebar, appbar, or breadcrumb — the layout shell owns those.
❌ Don't draw the shell with the appbar spanning full viewport width — sidebar is full-height on the left, appbar starts to the right of it.
