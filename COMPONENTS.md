# COMPONENTS.md — Canonical Component Index

Authoritative index of reusable UI pieces in Back Office V2. If a piece is not here, it does not exist in the system — do not reinvent it; open an issue.

Two classes of components are canonical:

1. **PrimeVue 4 components** used directly. We do not wrap them. Configure via props/slots and `--p-*` / `--c-*` tokens.
2. **`Base*` shared components** in `src/shared/components/` — compositions that extend PrimeVue patterns for this app.

Domain/page-local components (e.g. `DepositRequestsTable.vue`) are **not** listed here; they are private to their feature folder.

---

## 0. Reading order

Component behavior is fully specified in **focused base specs** in `design-guidelines/components/`:

| Spec | Covers |
|---|---|
| [base.design.md](design-guidelines/base.design.md) | Tokens, layout shell, **buttons**, chips, cards, icons, interaction patterns |
| [base.data-table.design.md](design-guidelines/components/base.data-table.design.md) | `BaseDataTable`, cells, totals row, records row, pagination, bulk actions, inspector, column visibility |
| [base.data-table-filters.design.md](design-guidelines/components/base.data-table-filters.design.md) | `BaseTableFilterBar`, `BaseTableFilter` (legacy panel) |
| [base.data-table-actions.design.md](design-guidelines/components/base.data-table-actions.design.md) | Action column above tables — Column settings, Refresh, Export, Create New |
| [base.forms.design.md](design-guidelines/components/base.forms.design.md) | Form fields, label/value pairs, column rules, `BaseDatePicker`, search input, error state |
| [base.dialogs.design.md](design-guidelines/components/base.dialogs.design.md) | `Dialog`, `BaseConfirmDialog`, `BaseAlertDialog`, drawer |

This index points each component to its spec — there are no per-component spec files.

---

## 1. PrimeVue (used directly)

Import auto-resolves via `@primevue/auto-import-resolver`. Do not wrap.

| Purpose | PrimeVue component | Spec |
|---|---|---|
| Action button | `Button` | [base.design.md §3.2](design-guidelines/base.design.md) |
| Single-line text | `InputText` | [base.forms.design.md](design-guidelines/components/base.forms.design.md) |
| Password with toggle | `Password` | [base.forms.design.md](design-guidelines/components/base.forms.design.md) |
| Select (single) | `Select` | [base.forms.design.md](design-guidelines/components/base.forms.design.md) |
| Multi-select | `MultiSelect` | [base.forms.design.md](design-guidelines/components/base.forms.design.md) |
| Checkbox / Radio / Switch | `Checkbox`, `RadioButton`, `InputSwitch` | [base.forms.design.md](design-guidelines/components/base.forms.design.md) |
| Text area | `Textarea` | [base.forms.design.md](design-guidelines/components/base.forms.design.md) |
| Numeric input | `InputNumber` | [base.forms.design.md](design-guidelines/components/base.forms.design.md) |
| Date | `DatePicker` — but prefer `BaseDatePicker` for table filters | [base.forms.design.md §6](design-guidelines/components/base.forms.design.md) |
| Chip / status | `Tag`, `Chip`, `Badge` | [base.design.md §3.4](design-guidelines/base.design.md) |
| Card surface | `Card` | [base.design.md §3.4](design-guidelines/base.design.md) |
| Dialog | `Dialog` — for confirmations prefer `BaseConfirmDialog` / `BaseAlertDialog` | [base.dialogs.design.md](design-guidelines/components/base.dialogs.design.md) |
| Drawer | `Drawer` | [base.dialogs.design.md §6](design-guidelines/components/base.dialogs.design.md) |
| Toast | `Toast` — mounted once via `BaseToast`; triggered by `useToast()` | [base.design.md §4.4](design-guidelines/base.design.md) |
| Tooltip | `v-tooltip` directive | — |
| Breadcrumb | `Breadcrumb` — wrapped in `LayoutDefaultBreadcrumb` | [LayoutDefault](design-guidelines/components/LayoutDefault.md) |
| Menu | `Menu`, `Menubar`, `ContextMenu`, `TieredMenu` | — |
| Tabs | `Tabs`, `TabList`, `TabPanels` | — |
| Table | `DataTable` — **for lists use `BaseDataTable`**, not raw `DataTable` | [base.data-table.design.md](design-guidelines/components/base.data-table.design.md) |
| Paginator | `Paginator` — wrapped in `BaseDataTablePagination` | [base.data-table.design.md §2.7](design-guidelines/components/base.data-table.design.md) |
| Messages | `Message`, `InlineMessage` | [base.forms.design.md §5](design-guidelines/components/base.forms.design.md) |
| Loading | `ProgressSpinner`, `ProgressBar`, `Skeleton` | [base.design.md §4.4](design-guidelines/base.design.md) |

See PrimeVue docs: https://primevue.org/

---

## 2. Shared `Base*` components

All live under `src/shared/components/`.

### Dialogs / overlays

| Component | File | Spec |
|---|---|---|
| BaseAlertDialog | `BaseAlertDialog.vue` | [base.dialogs.design.md §4](design-guidelines/components/base.dialogs.design.md) |
| BaseConfirmDialog | `BaseConfirmDialog.vue` | [base.dialogs.design.md §3](design-guidelines/components/base.dialogs.design.md) |
| BaseToast | `BaseToast.vue` | [base.design.md §4.4](design-guidelines/base.design.md) |

### Data tables

| Component | File | Spec |
|---|---|---|
| BaseDataTable | `base-data-table/BaseDataTable.vue` | [base.data-table.design.md](design-guidelines/components/base.data-table.design.md) |
| BaseDataTableBulkActions | `base-data-table/BaseDataTableBulkActions.vue` | [base.data-table.design.md §5](design-guidelines/components/base.data-table.design.md) |
| BaseDataTableCell | `base-data-table/BaseDataTableCell.vue` | [base.data-table.design.md §3](design-guidelines/components/base.data-table.design.md) |
| BaseDataTableInspector | `base-data-table/BaseDataTableInspector.vue` | [base.data-table.design.md §6](design-guidelines/components/base.data-table.design.md) |
| BaseDataTablePagination | `base-data-table/BaseDataTablePagination.vue` | [base.data-table.design.md §2.7](design-guidelines/components/base.data-table.design.md) |
| BaseColumnVisibility | `base-column-visibility/BaseColumnVisibility.vue` | [base.data-table.design.md §7](design-guidelines/components/base.data-table.design.md), [base.data-table-actions.design.md](design-guidelines/components/base.data-table-actions.design.md) |

### Filters

| Component | File | Spec |
|---|---|---|
| BaseTableFilter | `base-table-filter/BaseTableFilter.vue` | [base.data-table-filters.design.md §7](design-guidelines/components/base.data-table-filters.design.md) |
| BaseTableFilterBar | `base-table-filter/BaseTableFilterBar.vue` | [base.data-table-filters.design.md](design-guidelines/components/base.data-table-filters.design.md) |
| BaseTableFilterBarItem | `base-table-filter/BaseTableFilterBarItem.vue` | [base.data-table-filters.design.md §3](design-guidelines/components/base.data-table-filters.design.md) |
| BaseTableFilterMultiSelect | `base-table-filter/BaseTableFilterMultiSelect.vue` | [base.data-table-filters.design.md §3](design-guidelines/components/base.data-table-filters.design.md) |

### Date

| Component | File | Spec |
|---|---|---|
| BaseDatePicker | `base-date-picker/BaseDatePicker.vue` | [base.forms.design.md §6](design-guidelines/components/base.forms.design.md) |
| BaseDatePickerMonthYear | `base-date-picker/BaseDatePickerMonthYear.vue` | [base.forms.design.md §6](design-guidelines/components/base.forms.design.md) |
| BaseDatePickerPresets | `base-date-picker/BaseDatePickerPresets.vue` | [base.forms.design.md §6](design-guidelines/components/base.forms.design.md) |

### Base

| Component | File | Spec |
|---|---|---|
| BaseComponent | `BaseComponent.vue` | _internal extension point; not used directly in pages_ |

---

## 3. Layouts

| Component | File | Spec |
|---|---|---|
| LayoutDefault | `shared/layout/default/LayoutDefault.vue` | [components/LayoutDefault.md](design-guidelines/components/LayoutDefault.md) |
| LayoutDefaultHeader | `…/LayoutDefaultHeader.vue` | _inline — see LayoutDefault_ |
| LayoutDefaultSidebar | `…/LayoutDefaultSidebar.vue` | _inline — see LayoutDefault_ |
| LayoutDefaultBreadcrumb | `…/LayoutDefaultBreadcrumb.vue` | _inline — see LayoutDefault_ |
| LayoutBlank | `shared/layout/blank/LayoutBlank.vue` | [components/LayoutBlank.md](design-guidelines/components/LayoutBlank.md) |

---

## 4. Rules for this Index

- Every file under `src/shared/components/` **must** appear here, with a link to its spec section in a `base.*` file.
- New per-component spec files are **not** added — extend the relevant `base.*` spec instead.
- Adding a new `Base*` is an ask-first change.
- Renames/removals require a migration note in the PR.
- Do not add page-local components to this index.
