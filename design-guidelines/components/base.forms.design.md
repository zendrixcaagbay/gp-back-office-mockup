# base.forms.design.md — Forms & Form Fields

**Scope:** Every form, form field, and label-value display in Back Office V2.
**Primitives:** PrimeVue `InputText`, `Textarea`, `Select`, `MultiSelect`, `InputNumber`, `Password`, `Checkbox`, `RadioButton`, `InputSwitch`, `DatePicker` (via `BaseDatePicker`).
**See also:** [base.design.md](../base.design.md) (tokens) · [base.data-table.design.md](./base.data-table.design.md) (row height parity) · [base.dialogs.design.md](./base.dialogs.design.md) (forms in dialogs) · [base.data-table-filters.design.md](./base.data-table-filters.design.md) (filter inputs)

> **Rule of one:** Every form field stacks vertically — **label above input** — never inline. Field height is **`36px`** to match table row height for visual consistency.

---

## 1. Form Layout — Columns by Container Width

The grid that hosts label-value pairs (read-only definition lists *and* input forms) follows a fixed column rule based on the container width:

| Container width | Max columns of label + value pairs | Use when |
|---|---|---|
| **50% of viewport** (or in a `Dialog` at width `400`–`800`) | **2 columns** | Side panels, half-bleed sections, dialog forms |
| **100% of viewport** (or full-bleed page) | **3 columns** | Full-page forms, detail views, settings |

Each column hosts a vertical stack of label-on-top, value/input-below pairs. Wrapping rules:

- On `< md` (`< 768px`), collapse all multi-column layouts to **1 column**.
- A field that intrinsically needs full width (textarea, file dropzone, rich editor) **spans all columns** in its row — never split.
- Don't exceed the column max even if the container looks like it could fit more — exceeding it is the smell that the page should be wider, not denser.

### Implementation

| Container | Tailwind grid | CSS gap |
|---|---|---|
| 50% / 2-col | `grid grid-cols-1 md:grid-cols-2 gap-y-4 gap-x-6` | row `16px`, column `24px` |
| 100% / 3-col | `grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-y-4 gap-x-6` | row `16px`, column `24px` |
| Full-width field | `col-span-full` | — |

### 1.1 Form Panel Header

Applies to form sections — panels or cards that contain **input fields or label-value pairs**. This rule does **not** apply to metric cards, stat cards, or purely informational cards.

Every form panel must have a **header row** with a title and an optional action button.

| Element | Property | Value |
|---|---|---|
| **Panel title** | Font size | `text-sm` (`0.875rem`) |
|                 | Font weight | `600` |
|                 | Color | `var(--c-text)` |
|                 | **Bottom border** | `1px solid var(--c-border)` |
|                 | Padding bottom | `10px` |
|                 | Margin bottom | `16px` |
| **Header row** | Layout | `flex items-center justify-between` |

**Action button placement — two scenarios:**

| Scenario | Button placement |
|---|---|
| **Each form panel has its own action** (e.g. multiple independent sections each saving separately) | Top-right corner of **that panel's header row**, beside the panel title |
| **One action applies to the entire page** (e.g. a single Save or Edit for a full settings page) | Top-right corner of the **page**, above all panels — in the same row as the page heading |

```html
<!-- Per-panel action -->
<div class="flex items-center justify-between border-b border-surface pb-3 mb-4">
  <h3 class="text-sm font-semibold">Panel Title</h3>
  <Button label="Edit" size="small" />
</div>
<div class="grid grid-cols-1 md:grid-cols-2 gap-y-4 gap-x-6">
  <!-- fields -->
</div>

<!-- Page-level action (before all panels) -->
<div class="flex items-center justify-between mb-6">
  <h1 class="text-2xl font-bold">Page Title</h1>
  <Button label="Save All" />
</div>
<!-- form panels follow -->
```

Footer actions (`Cancel` / `Submit`) are reserved for dialogs and sequential flows — see §8. Do not place page-level form actions in the footer for inline edit pages.

---

## 2. Label + Value Pair

This is the canonical unit. The same structure is used for both **read-only display** (definition list) and **input forms** — the only difference is whether the value slot holds text or an input control.

| Slot | Property | Value |
|---|---|---|
| **Wrapper**       | Display              | `flex flex-col` |
|                   | Gap (label → value)  | `5px` |
| **Label**         | Font size            | `12px` (`text-xs`) |
|                   | Font weight          | `500` |
|                   | **Color**            | **`var(--c-text)`** — the strongest text token (resolves to `#1e293b` light / `#f1f5f9` dark, i.e. near-white in dark mode) |
|                   | Line height          | `1.4` |
|                   | Margin               | `0` |
| **Value (read)**  | Font size            | `13px` (`text-sm`) |
|                   | Font weight          | `400` |
|                   | **Color**            | **`var(--c-text-muted)`** |
|                   | Line height          | `1.4` |
| **Value (input)** | Height               | **`36px`** |
|                   | Background           | **`var(--c-surface-2)`** |
|                   | Text color           | `var(--c-text)` |
|                   | Border               | `1px solid var(--c-border-strong)` |
|                   | Radius               | `var(--radius-md)` |
|                   | Padding              | `0 12px` |
|                   | Font size            | `13px` |
| **Hint**          | Font size            | `12px`, color `var(--c-text-muted)`, margin-top `4px` |
| **Error message** | See §5 |

> **Why the label/value contrast?** Labels carry high-contrast (the strongest text token), values are muted. Together they read as "field name: data" rather than two equal lines.

---

## 3. Field Heights — Canonical 36px

| Element | Height |
|---|---|
| **Form input** (text, number, password, select, date) | **`36px`** |
| **Toggle / switch**                                    | `20px` (track), `34px` width |
| **Checkbox / radio**                                   | `16px` × `16px` |
| **Textarea**                                           | `min-height: 72px` (resize vertical) |
| **Table row**                                          | **`36px`** (matches input height) |
| **Button (default)**                                   | `36px` (matches input height — see [base.design.md §3.2](../base.design.md)) |

This `36px` baseline keeps form fields, table cells, and inline buttons visually aligned in the same row.

---

## 4. Field Backgrounds & States

All standard inputs share the same fill: **`var(--c-surface-2)`**. This is the "filled" form style.

| Field type            | Background           | Notes |
|---|---|---|
| `InputText` (text, email, number) | `var(--c-surface-2)` | Single line, height `36px` |
| `InputNumber`                     | `var(--c-surface-2)` | Right-align numeric value |
| `Password`                        | `var(--c-surface-2)` | Use `toggle-mask`, never a custom show/hide |
| `Textarea`                        | `var(--c-surface-2)` | `min-height: 72px`, resize vertical |
| `Select`                          | `var(--c-surface-2)` | Lucide `ChevronDown` (`14px`) right `10px` |
| `MultiSelect`                     | `var(--c-surface-2)` | Selections render as PrimeVue `Chip` inside the field |
| `DatePicker` (`BaseDatePicker`)   | `var(--c-surface-2)` | **Always** show Lucide `Calendar` icon (`14px`) on the right (`10px` from edge) |
| `Search` (text input filter)      | `var(--c-surface-2)` | **Always** show Lucide `Search` icon (`14px`) on the **left** (`10px` from edge); input padding-left `32px` |
| `Checkbox` / `RadioButton`        | `var(--c-surface)`   | Border `var(--c-border-strong)`; checked uses `var(--c-primary)` |
| `InputSwitch` (toggle)            | track `var(--s-300)` (light) / `var(--s-700)` (dark) | On state: track `var(--c-primary)` |

### State transitions

| State | Border | Background | Notes |
|---|---|---|---|
| Default     | `1px solid var(--c-border-strong)` | `var(--c-surface-2)` | |
| Hover       | `1px solid var(--s-400)` | `var(--c-surface-2)` | |
| Focus       | `1px solid var(--c-primary)` | `var(--c-surface-2)` | + `box-shadow: 0 0 0 3px color-mix(in srgb, var(--c-primary) 18%, transparent)` |
| Disabled    | `1px solid var(--c-border)` | `var(--s-100)` light / `var(--s-800)` dark | `color: var(--c-text-muted)`, cursor `not-allowed`, `opacity: 1` |
| **Invalid** | **`1px solid var(--red-500)`** | `var(--c-surface-2)` | See §5 |

---

## 5. Error / Invalid State

When validation fails:

| Element | Property | Value |
|---|---|---|
| **Input border**        | Color   | **`var(--red-500)`** |
| **Error message wrapper** | Layout | `display: flex; align-items: center; gap: 5px` |
|                         | Margin top | `4px` |
| **Error icon**          | Source  | Lucide **`AlertCircle`** (or `XCircle` for blocking errors) |
|                         | Size    | `14px` |
|                         | Color   | `var(--red-500)` |
| **Error text**          | Font size | `12px` |
|                         | Color   | `var(--red-500)` |
|                         | Weight  | `400` |
|                         | aria    | Wrapper has `aria-live="polite"`; input has `aria-describedby` pointing to the message id |

```html
<div class="field">
  <label for="email">Email</label>
  <input id="email" class="input" data-state="invalid" aria-describedby="email-error" />
  <span id="email-error" class="error-msg" aria-live="polite">
    <LucideAlertCircle :size="14" />
    Email is required.
  </span>
</div>
```

**Never** rely on color alone — the icon must always accompany the message for accessibility.

---

## 6. Date Picker (BaseDatePicker)

Source: `src/shared/components/base-date-picker/BaseDatePicker.vue` — extends PrimeVue `DatePicker`.

- The canonical date / date-range control. **Do not render bare PrimeVue `DatePicker`** for filters.
- Always renders a **calendar icon** (Lucide `Calendar`, `14px`) on the right edge.
- Includes preset shortcuts (Today, Yesterday, This week, Last 30 days, …) via `BaseDatePickerPresets`. Don't reimplement presets per page.
- Includes month/year navigator via `BaseDatePickerMonthYear`.
- Emits a `DateRangeValue` (see `@/shared/types/base-table-filter.ts`) — `startDate` / `endDate` strings, **not raw Date objects**.
- Localize via `dayjs` — timezone-safe ISO serialization.
- Default range to a sensible window (e.g. last 7 days) on heavy tables.
- Don't compose two `BaseDatePicker`s side-by-side to fake a range — use a single range-mode instance.
- Don't mutate the preset list per page; propose new presets as an issue.

### Embedded in a filter bar

```ts
const filterItems = [
  { key: 'dateRange', type: 'date-range', label: t('filters.dateRange') },
  // …
]
```

---

## 7. Search Input

Any text input used for free-text searching follows the same rules as a regular text input, **plus**:

| Property | Value |
|---|---|
| Icon         | Lucide **`Search`**, `14px`, color `var(--c-text-muted)` |
| Icon position | Left, `10px` from edge, vertically centered |
| Input padding-left | `32px` (to clear the icon) |
| Placeholder  | `text-muted-color`, sentence-case (`"Search players…"`) |

---

## 8. Form Footer Actions

| Position | Buttons (left → right) | Notes |
|---|---|---|
| **Left**  | (Optional) Destructive — `Delete`, `Discard`  | Only on edit views with destructive intent; uses `danger` variant |
| **Right** | `Cancel` (secondary) → `Submit`/`Save` (primary) | `8px` gap, `Submit` last |

- All buttons are PrimeVue `Button` (no custom controls). See [base.design.md §3.2](../base.design.md) for variant tokens.
- Disable `Submit` while the form is invalid or submitting; show loading state on the button.
- Esc cancels (with confirm if dirty); Enter submits when focus is in a single-line input.

---

## 9. Accessibility

- `<label for="…">` paired with the input `id` — never wrap the input *and* use a separate label.
- Required fields: visible asterisk + `aria-required="true"`.
- Errors announced via `aria-live="polite"` on the message wrapper; input gets `aria-invalid="true"` and `aria-describedby="<message-id>"`.
- Help text linked via `aria-describedby` (alongside any error id).
- Inputs are reachable via Tab in source order; focus ring uses `var(--c-focus-ring)` and is **never** removed.
- Disabled inputs are not focusable; read-only inputs **are** focusable.

---

## 10. Do / Don't

✅ Label above input — vertical stack with `5px` gap.
✅ Field height `36px` — same as table rows and default buttons.
✅ Inputs use `var(--c-surface-2)` background.
✅ Date inputs always show the calendar icon; search inputs always show the search icon.
✅ Errors include a Lucide `AlertCircle` icon (`14px`), color `var(--red-500)`, gap `5px`.
✅ Invalid input border is `var(--red-500)`.
✅ Read-only label-value pairs: label `var(--c-text)`, value `var(--c-text-muted)`.
✅ Two-column layout in 50% containers; three-column layout in 100% containers; collapse to one on `< md`.
✅ Form panel titles (on panels containing input fields) have a bottom border (`1px solid var(--c-border)`).
✅ Per-panel action button is in the panel header, top-right, beside the panel title.
✅ Page-level action (applies to all panels) is top-right of the page, before any panels.
❌ Don't place labels inline with inputs.
❌ Don't introduce custom show/hide on password fields — use `Password` with `toggle-mask`.
❌ Don't fake a date range with two single date pickers.
❌ Don't use color alone to signal an error — always include the icon.
❌ Don't exceed the per-container column max to "fit more" — widen the container or split the form.
❌ Don't remove the focus ring or override field heights with arbitrary values.
❌ Don't apply the form panel header bottom border to metric cards or purely informational cards.
❌ Don't place page-level form actions in the footer for inline edit pages — footer actions are for dialogs and sequential flows only.
