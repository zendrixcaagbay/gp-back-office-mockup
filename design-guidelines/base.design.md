# base.design.md — Back Office V2 Foundations

**Framework:** Vue 3.5 + **PrimeVue 4.5** (Styled, Aura preset) + **Tailwind CSS 4** + `tailwindcss-primeui`
**Role:** The single source of truth. Every component spec, page spec, mockup, and screenshot reproduction **must** consult this file **before anything else**.

> **Non-negotiable:** No design or implementation work may begin without first consulting this file. Tokens defined here are the canonical vocabulary for the entire system. If a value is not in this file, it is either (a) defined in a component spec that extends this file, or (b) a gap that must be raised — never invented inline.

**Reading order:** `base.design.md` → relevant `base.<topic>.design.md` (table / forms / filters / actions / dialogs) → `pages/_patterns/<pattern>.md` → `pages/<module>/<page>.md`. Conflicts resolve upward — the base always wins.

**Companion specs (focused base files):**

| Spec | Covers |
|---|---|
| [base.design.md](./base.design.md) | Tokens, layout shell, buttons, chips, cards, icons, interaction patterns (this file) |
| [base.data-table.design.md](./components/base.data-table.design.md) | `BaseDataTable`, cells, totals row, records row, pagination, bulk actions, inspector, column visibility |
| [base.data-table-filters.design.md](./components/base.data-table-filters.design.md) | `BaseTableFilterBar` and the legacy `BaseTableFilter` panel |
| [base.data-table-actions.design.md](./components/base.data-table-actions.design.md) | Action column above the table — Column settings, Refresh, Export, Create New |
| [base.forms.design.md](./components/base.forms.design.md) | Form fields, label/value pairs, column rules, date picker, search input, error state |
| [base.dialogs.design.md](./components/base.dialogs.design.md) | `Dialog`, `BaseConfirmDialog`, `BaseAlertDialog`, drawer rules |

---

## 1. Theme & Tokens

Tokens are CSS custom properties (`--kebab-case`). **Hardcoded values (hex, px, ms, raw rem) are forbidden in any component, page, or mockup.** Every visual value must resolve to a token below.

### 1.1 PrimeVue Theme — Primary Palette `--p-primary-*`

Swappable family bound by `[data-primary="<name>"]` on the root. Default is `indigo`. Never reference a raw palette (`--indigo-500`) in a component — always go through `--p-primary-*` so theme switching works.

| Token | Indigo (default) | Emerald | Blue | Violet | Rose | Amber |
|---|---|---|---|---|---|---|
| `--p-primary-50`  | `#eef2ff` | `#ecfdf5` | `#eff6ff` | `#f5f3ff` | `#fff1f2` | `#fffbeb` |
| `--p-primary-100` | `#e0e7ff` | `#d1fae5` | `#dbeafe` | `#ede9fe` | `#ffe4e6` | `#fef3c7` |
| `--p-primary-200` | `#c7d2fe` | `#a7f3d0` | `#bfdbfe` | `#ddd6fe` | `#fecdd3` | `#fde68a` |
| `--p-primary-300` | `#a5b4fc` | `#6ee7b7` | `#93c5fd` | `#c4b5fd` | `#fda4af` | `#fcd34d` |
| `--p-primary-400` | `#818cf8` | `#34d399` | `#60a5fa` | `#a78bfa` | `#fb7185` | `#fbbf24` |
| `--p-primary-500` | `#6366f1` | `#10b981` | `#3b82f6` | `#8b5cf6` | `#f43f5e` | `#f59e0b` |
| `--p-primary-600` | `#4f46e5` | `#059669` | `#2563eb` | `#7c3aed` | `#e11d48` | `#d97706` |
| `--p-primary-700` | `#4338ca` | `#047857` | `#1d4ed8` | `#6d28d9` | `#be123c` | `#b45309` |
| `--p-primary-800` | `#3730a3` | `#065f46` | `#1e40af` | `#5b21b6` | `#9f1239` | `#92400e` |
| `--p-primary-900` | `#312e81` | `#064e3b` | `#1e3a8a` | `#4c1d95` | `#881337` | `#78350f` |
| `--p-primary-950` | `#1e1b4b` | `#022c22` | `#172554` | `#2e1065` | `#4c0519` | `#451a03` |

### 1.2 Surface (Neutral) `--s-*`

Bound by `[data-surface="<name>"]` on the root. Default is `slate`.

| Token | Slate (default) | Zinc | Gray | Stone |
|---|---|---|---|---|
| `--s-0`   | `#ffffff` | `#ffffff` | `#ffffff` | `#ffffff` |
| `--s-50`  | `#f8fafc` | `#fafafa` | `#f9fafb` | `#fafaf9` |
| `--s-100` | `#f1f5f9` | `#f4f4f5` | `#f3f4f6` | `#f5f5f4` |
| `--s-200` | `#e2e8f0` | `#e4e4e7` | `#e5e7eb` | `#e7e5e4` |
| `--s-300` | `#cbd5e1` | `#d4d4d8` | `#d1d5db` | `#d6d3d1` |
| `--s-400` | `#94a3b8` | `#a1a1aa` | `#9ca3af` | `#a8a29e` |
| `--s-500` | `#64748b` | `#71717a` | `#6b7280` | `#78716c` |
| `--s-600` | `#475569` | `#52525b` | `#4b5563` | `#57534e` |
| `--s-700` | `#334155` | `#3f3f46` | `#374151` | `#44403c` |
| `--s-800` | `#1e293b` | `#27272a` | `#1f2937` | `#292524` |
| `--s-900` | `#0f172a` | `#18181b` | `#111827` | `#1c1917` |
| `--s-950` | `#020617` | `#09090b` | `#030712` | `#0c0a09` |

### 1.3 Canonical Semantic Tokens `--c-*`

These are the tokens components reach for **first**. They re-map automatically in dark mode (`.dark-mode` on root).

| Token | Light value | Dark value | Purpose |
|---|---|---|---|
| `--c-bg`              | `var(--s-50)`  | `var(--s-950)` | Page background |
| `--c-surface`         | `var(--s-0)`   | `var(--s-900)` | Card / panel / dialog background |
| `--c-surface-2`       | `var(--s-50)`  | `var(--s-800)` | Form input background, table header, hover |
| `--c-surface-3`       | `var(--s-100)` | `var(--s-800)` | Pressed / second-level hover |
| `--c-border`          | `var(--s-200)` | `var(--s-700)` | Dividers, panel borders |
| `--c-border-strong`   | `var(--s-300)` | `var(--s-600)` | Field borders, emphasis |
| `--c-text`            | `var(--s-800)` | `#f1f5f9`      | Default text |
| `--c-text-muted`      | `var(--s-500)` | `var(--s-400)` | Secondary / labels |
| `--c-text-subtle`     | `var(--s-400)` | `var(--s-500)` | Disabled / placeholder |
| `--c-primary`         | `var(--p-primary-500)` | `var(--p-primary-400)` | Primary action |
| `--c-primary-hover`   | `var(--p-primary-600)` | `var(--p-primary-300)` | Hover |
| `--c-primary-active`  | `var(--p-primary-700)` | `var(--p-primary-200)` | Pressed |
| `--c-primary-contrast`| `#ffffff` | `var(--s-950)` | Text on primary |
| `--c-highlight-bg`    | `var(--p-primary-50)`  | `mix(primary-400 16%)` | Selected rows, active nav |
| `--c-highlight-fg`    | `var(--p-primary-700)` | `#ffffff` | Selected text |
| `--c-focus-ring`      | `var(--p-primary-500)` | `var(--p-primary-400)` | Keyboard focus outline |
| `--c-success`         | `#10b981` | `#10b981` | Success |
| `--c-success-bg`      | `#ecfdf5` | `mix(emerald-500 18%)` | Success background |
| `--c-warn`            | `#f59e0b` | `#f59e0b` | Warning |
| `--c-warn-bg`         | `#fffbeb` | `mix(amber-500 18%)` | Warning background |
| `--c-danger`          | `#ef4444` | `#ef4444` | Error / destructive |
| `--c-danger-bg`       | `#fef2f2` | `mix(red-500 18%)` | Danger background |
| `--c-info`            | `#0ea5e9` | `#0ea5e9` | Informational |
| `--c-info-bg`         | `#f0f9ff` | `mix(sky-500 18%)` | Info background |

### 1.4 Typography

Family: `Inter` variable (UI), `JetBrains Mono` (code, numerics). Base size: `14px` on `<html>`. Weights: `400`, `500`, `600`, `700`.

| Role | Tailwind | Size | Line height | Weight | Usage |
|---|---|---|---|---|---|
| Page title (h1)        | `text-2xl`   | `1.75rem` (24.5px) | `1.2`  | `600` | Main page heading |
| Section title (h2)     | `text-lg`    | `1.125rem` (15.75px) | `1.3` | `600` | Section heading |
| Subsection (h3)        | `text-base`  | `1rem` (14px)      | `1.4`  | `600` | Subsection / card title |
| Panel title (h4)       | `text-sm`    | `0.875rem` (12.25px) | `1.4` | `600` | Panel header |
| Body                   | `text-sm`    | `0.875rem` (12.25px) | `1.5` | `400` | Default body text |
| Body emphasized        | `text-sm`    | `0.875rem`         | `1.5`  | `500` | Inline emphasis, button text |
| Small / caption        | `text-xs`    | `0.75rem` (10.5px)   | `1.4` | `400` | Hints, captions, metadata |
| Label                  | `text-xs`    | `0.75rem`          | `1.4`  | `500` | Form labels, uppercase headers |
| Numeric (table cells)  | `font-mono`  | `0.82rem`          | `1.4`  | `400` | Right-aligned amounts |

### 1.5 Spacing Scale

Tailwind utilities (`p-*`, `m-*`, `gap-*`) on a 4px base. Never write arbitrary spacing — pick a token-aligned step.

| Token | Tailwind | Pixels | Usage |
|---|---|---|---|
| `space-0`  | `0`     | `0px`   | No spacing |
| `space-1`  | `p-1`   | `4px`   | Tight icon gap, badge padding |
| `space-2`  | `p-2`   | `8px`   | Compact button gap, chip padding |
| `space-3`  | `p-3`   | `12px`  | Card inner gap, form row gap |
| `space-4`  | `p-4`   | `16px`  | Default section padding |
| `space-5`  | `p-5`   | `20px`  | **Card padding (canonical)** |
| `space-6`  | `p-6`   | `24px`  | Page content padding |
| `space-8`  | `p-8`   | `32px`  | Page header bottom margin |
| `space-10` | `p-10`  | `40px`  | Top-level section breaks |
| `space-12` | `p-12`  | `48px`  | Hero / empty-state spacing |

### 1.6 Radius

Bound by `[data-radius="<preset>"]`: `sharp`, `default` (current), `soft`.

| Token | Sharp | Default | Soft | Usage |
|---|---|---|---|---|
| `--radius-none` | `0`   | `0`   | `0`    | Squared corners |
| `--radius-xs`   | `0`   | `2px` | `4px`  | Hairline accents |
| `--radius-sm`   | `1px` | `4px` | `8px`  | Badges, chips, small inputs |
| `--radius-md`   | `2px` | `6px` | `10px` | **Buttons, inputs, menu items** |
| `--radius-lg`   | `3px` | `8px` | `14px` | **Panels, tables, cards** |
| `--radius-xl`   | `4px` | `12px`| `20px` | Dialogs, drawers |
| (rounded-full)  | `999px` | `999px` | `999px` | Avatars, toggles, count badges |

### 1.7 Shadow

Re-mapped automatically for dark mode.

| Token | Light | Usage |
|---|---|---|
| `--shadow-xs` | `0 1px 2px 0 rgba(15,23,42,.04)` | Inputs, subtle elevation |
| `--shadow-sm` | `0 1px 2px 0 rgba(15,23,42,.05), 0 1px 3px 0 rgba(15,23,42,.06)` | Cards (default) |
| `--shadow-md` | `0 2px 4px -2px rgba(15,23,42,.06), 0 4px 6px -1px rgba(15,23,42,.08)` | Menus, dropdowns |
| `--shadow-lg` | `0 4px 6px -4px rgba(15,23,42,.08), 0 10px 15px -3px rgba(15,23,42,.10)` | Toasts, popovers |
| `--shadow-xl` | `0 10px 10px -5px rgba(15,23,42,.08), 0 20px 25px -5px rgba(15,23,42,.10)` | Dialogs |

### 1.8 Density, Motion, Breakpoints

| Token | Value | Notes |
|---|---|---|
| `--density-scale` (compact)     | `1`     | Default |
| `--density-scale` (comfortable) | `1.15`  | Multiply paddings by `var(--density-scale)`; never hardcode |
| `--transition-duration` | `0.2s`  | Default |
| `--transition-fast`     | `0.15s` | Hover, focus, micro-interactions |

Breakpoints (Tailwind defaults): `sm` 640 · `md` 768 · `lg` 1024 · `xl` 1280 · `2xl` 1536.

### 1.9 Adding a New Token

If, and only if, no existing token expresses what you need:

1. **Stop.** Do not inline the value.
2. Propose a new token in this file (global) or in the relevant component spec (scoped).
3. **Naming:** must be a CSS custom property starting with `--`.
   - Component-scoped: `--btn-*`, `--card-*`, `--nav-*`, `--table-*`. Must resolve to a canonical `--c-*`, `--s-*`, `--p-primary-*`, `--radius-*`, or `--shadow-*` token — never to a raw hex/px.
   - Global: only added to this file, only after review.
4. Document where it resolves and why a canonical token didn't fit.

---

## 2. Layout Shell

Every authenticated page renders inside `LayoutDefault`. Only `/login`, `/403`, and `*` (404) render inside `LayoutBlank`.

| Shell | File | Used by |
|---|---|---|
| **LayoutDefault** | `src/shared/layout/default/LayoutDefault.vue` | Every authenticated page |
| **LayoutBlank**   | `src/shared/layout/blank/LayoutBlank.vue`     | `/login`, `/403`, `*` |

### 2.1 Composition

```
┌────────────┬──────────────────────────────────────┐
│            │  Appbar (search · clock · user)      │
│  Sidebar   ├──────────────────────────────────────┤
│            │  Breadcrumb                          │
│  (full     │                                      │
│   height,  │  Page Content (router-view, p-6)     │
│   left)    │                                      │
│            │                                      │
└────────────┴──────────────────────────────────────┘
```

| Slot | Component | Notes |
|---|---|---|
| Sidebar    | `LayoutDefaultSidebar`    | Full viewport height, fixed left, width `260px` |
| Appbar     | `LayoutDefaultHeader`     | Sticky top, **starts to the right of the sidebar**, height `~56px`; bottom border `1px solid var(--c-border)` |
| Breadcrumb | `LayoutDefaultBreadcrumb` | Sits directly below the appbar, inside the right column; **no border below it** — flows directly into page content |
| Content    | `<router-view>`           | Padded `p-6`; max-width `1240px` |

### 2.2 Critical Rule — Sidebar and Appbar are Siblings

The **Appbar must not extend across the full viewport width**, and the sidebar must not be tucked under the appbar. They are two columns sitting at the same top alignment:

- **Wrong:** Appbar full-width across the top, sidebar starts below it.
- **Right:** Sidebar full-height on the left; appbar fills the remaining width to its right, starting from `y=0`.

Implementation: a top-level grid `grid-template-columns: 260px 1fr; min-height: 100vh;`. Sidebar in column 1 (rows span all). Appbar + breadcrumb + content stack inside column 2.

Breadcrumb items are set per-page via `useBreadcrumb().setPageItems(...)`.

---

## 3. Shared Components

All primitives are PrimeVue used **directly** (`Button`, `InputText`, `Select`, `Dialog`, `Tabs`, `Message`, `Tooltip`, …). The only wrapper allowed today is `BaseDataTable`. No ad-hoc primitives.

### 3.1 Dialogs

> See [base.dialogs.design.md](./components/base.dialogs.design.md) for the full spec (severity rules, focus, mask behavior, drawer guidance).

| Width | Use for |
|---|---|
| **`400px`**  | Small forms, confirmations. **Minimum modal width** — never narrower. |
| **`800px`**  | Medium forms (most CRUD create / edit) |
| **`1000px`** | Large forms with side-by-side fields, or embedded tables |

| Property | Value |
|---|---|
| Background       | `var(--c-surface)` |
| Border           | `1px solid var(--c-border)` |
| Radius           | `var(--radius-xl)` |
| Shadow           | `var(--shadow-xl)` |
| Header padding   | `16px 20px`, bottom border `var(--c-border)` |
| Body padding     | `16px 20px` |
| Footer           | `12px 20px`, background `var(--c-surface-2)`, top border `var(--c-border)`, buttons right-aligned with `8px` gap |

### 3.2 Buttons

> **Authoritative button spec.** Every button in the app is a PrimeVue `Button` configured with these variants and these values. Do not skin custom controls to look like buttons; do not override the canonical metrics below.

#### Variants — by semantic intent

| Variant | When to use | Background | Text | Border |
|---|---|---|---|---|
| **Primary CTA**         | Main action on a page or dialog (Save, Submit, Create) — **primary color** | `var(--c-primary)`     | `var(--c-primary-contrast)` | `var(--c-primary)` |
| **Destructive**         | Delete, revoke, irreversible — **danger color**                            | `var(--c-danger)` (`var(--red-500)`) | `#ffffff` | `var(--c-danger)` |
| **Cancel / Secondary**  | Cancel, back, secondary action — **secondary color**                       | `var(--c-surface-2)`   | `var(--c-text)`             | `var(--c-border)` |
| Outline                 | Tertiary action that needs primary affinity                                | `transparent`          | `var(--c-primary)`          | `var(--c-primary)` |
| Ghost / Text            | Inline / icon-only / table row actions                                     | `transparent`          | `var(--c-text)`             | `transparent` |
| Success / Warn / Info   | Status-driven actions in dialogs and toolbars                              | `var(--c-success|warn|info)` | `#ffffff` | matches background |

#### Canonical metrics — apply to **every** button

| Property | Value |
|---|---|
| **Padding**     | **`10px 20px`** |
| **Font size**   | **`14px`** |
| **Font weight** | **`600`** (semi-bold) |
| Line height     | `1.2` |
| **Icon gap**    | **`5px`** (between icon and label) |
| **Icon size**   | **`14px`** (Lucide) |
| Border radius   | `var(--radius-md)` |
| Default height  | `36px` (matches form fields and table rows — see [base.forms.design.md §3](./components/base.forms.design.md)) |
| Border width    | `1px` (transparent on filled variants — keeps height stable across variants) |
| Transition      | `var(--transition-fast)` for `background-color`, `border-color`, `color`, `box-shadow` |
| Focus ring      | `2px solid var(--c-focus-ring)`, `2px` offset (never removed) |
| Disabled        | `opacity: 0.55; cursor: not-allowed` |
| White-space     | `nowrap` |

#### State matrix

| Variant   | Default                         | Hover                              | Active                              | Disabled |
|---|---|---|---|---|
| Primary   | `--c-primary`                   | `--c-primary-hover`                | `--c-primary-active`                | `opacity: .55` |
| Cancel    | `--c-surface-2` / `--c-border`  | `--c-surface-3` / `--c-border-strong` | `--c-surface-3` (filter `brightness(.97)`) | `opacity: .55` |
| Destructive | `--red-500`                   | `--red-600`                        | `#b91c1c`                           | `opacity: .55` |
| Outline   | transparent / `--c-primary`     | `--c-highlight-bg`                 | `--c-highlight-bg` (deeper)         | `opacity: .55` |
| Ghost     | transparent                     | `--c-surface-2`                    | `--c-surface-3`                     | `opacity: .55` |

#### Sizes (deviate from default only when justified)

| Size | Padding | Font size | Height | Icon size |
|---|---|---|---|---|
| `sm` | `6px 12px`  | `13px` | `30px` | `14px` |
| **default** | **`10px 20px`** | **`14px`** | **`36px`** | **`14px`** |
| `lg` | `12px 24px` | `15px` | `42px` | `14px` |

Weight (`600`), icon gap (`5px`), and icon size (`14px`) are **constant** across sizes — only padding, font size, and height change.

#### Icon-only buttons (e.g. Refresh, Export, Column settings)

| Property | Value |
|---|---|
| Width × Height | `36px × 36px` |
| Padding        | `0` |
| Icon size      | `14px` (Lucide) |
| Variant        | Ghost / Text |
| **`aria-label`** | **Required** |
| Tooltip        | PrimeVue `v-tooltip` mirrors the `aria-label` |

#### Loading state

- Replace the leading icon with a spinner (`14px`, `currentColor`, top-border `transparent`).
- Disable the button (`aria-busy="true"`); preserve the label.
- Don't change variant on loading.

#### Implementation example

```vue
<!-- Primary CTA -->
<Button class="primary" @click="save">
  <LucideSave :size="14" />
  {{ t('global.labels.save') }}
</Button>

<!-- Destructive -->
<Button severity="danger" @click="confirmDelete">
  <LucideTrash2 :size="14" />
  {{ t('global.labels.delete') }}
</Button>

<!-- Cancel / Secondary -->
<Button severity="secondary" @click="close">
  {{ t('global.labels.cancel') }}
</Button>

<!-- Icon-only -->
<Button text :aria-label="t('global.labels.refresh')" v-tooltip.bottom="t('global.labels.refresh')" @click="refresh">
  <LucideRefreshCw :size="14" />
</Button>
```

### 3.3 Tables

> Full spec: [base.data-table.design.md](./components/base.data-table.design.md). Filters: [base.data-table-filters.design.md](./components/base.data-table-filters.design.md). Action column: [base.data-table-actions.design.md](./components/base.data-table-actions.design.md).

Summary of canonical rules:

| Element | Rule |
|---|---|
| Wrapper             | `BaseDataTable` — never raw PrimeVue `DataTable` |
| Header row          | **Darker** background `var(--c-surface-2)`, `12px / 600` |
| Body row hover      | Background `var(--c-surface-2)` |
| Body row height     | **`36px`** (matches form fields and buttons) |
| Cell padding        | `10px 12px` |
| Selected row        | Background `var(--c-highlight-bg)`, text `var(--c-highlight-fg)` |
| Amount / numeric    | **Right-aligned**, `font-variant-numeric: tabular-nums` |
| **Total row**       | **Last row inside the table**, above the records row & pagination |
| Footer order        | Total row → records row → pagination |
| Filter bar + action column | **Siblings** above the table, never inside `#header` |

### 3.4 Chips, Cards, Dividers

| Element | Property | Value |
|---|---|---|
| **Chip**    | Background    | `var(--c-surface)` |
|             | Border        | `1px solid var(--c-border)` |
|             | Radius        | `999px` |
|             | Padding       | `3px 4px 3px 10px` |
|             | Font size     | `12px` |
| **Card**    | Background    | `var(--c-surface)` |
|             | Border        | `1px solid var(--c-border)` |
|             | Radius        | `var(--radius-lg)` |
|             | **Padding**   | **`20px`** (canonical) |
|             | Shadow        | `var(--shadow-sm)` |
| **Divider** | Color         | `var(--c-border)` |
|             | Thickness     | `1px` |
|             | Use           | Horizontal section breaks, vertical inline separators (`width: 1px`, `height: 1em`) |

### 3.5 Forms

> Full spec: [base.forms.design.md](./components/base.forms.design.md) — including the column rules (50% → 2 cols, 100% → 3 cols), label/value pairs, error state with icon, and date/search icon requirements.

Summary of canonical rules:

| Rule | Value |
|---|---|
| Label position           | **Above** the input (never inline); `5px` gap |
| Label color              | `var(--c-text)` (strongest text — near-white in dark mode) |
| Read-only value color    | `var(--c-text-muted)` |
| Input height             | **`36px`** |
| Input background         | **`var(--c-surface-2)`** |
| Date picker              | Always shows a Lucide `Calendar` icon (`14px`) on the right |
| Search input             | Always shows a Lucide `Search` icon (`14px`) on the left |
| Error icon               | Lucide `AlertCircle` (`14px`), color `var(--red-500)`, gap `5px` |
| Error / invalid border   | **`var(--red-500)`** |
| Column rule (50% width)  | Max **2 columns** of label + value pairs |
| Column rule (100% width) | Max **3 columns** of label + value pairs |

### 3.6 Icons

- **Always use the [Lucide](https://lucide.dev) icon set.** No PrimeIcons, no Material Icons, no FontAwesome, no inline SVGs hand-drawn for one-off use.
- Default size: `14px` (matches button icon size); `16px` for input affixes; `20px` for empty/error states.
- Color: `currentColor` — let the parent control color via `var(--c-text)` / `var(--c-text-muted)` / variant tokens.
- Icon-only buttons require `aria-label`.

---

## 4. Interaction Patterns

### 4.1 List pages

The most common page type — see `pages/_patterns/list-page.md` for the canonical layout. Detailed specs:
[base.data-table.design.md](./components/base.data-table.design.md) · [base.data-table-filters.design.md](./components/base.data-table-filters.design.md) · [base.data-table-actions.design.md](./components/base.data-table-actions.design.md).

| Slot | Component / rule |
|---|---|
| Page header       | Title + description; Create-style CTAs **do not** live here |
| Filter bar        | `BaseTableFilterBar`, sibling **above** the table (left) |
| Action column     | Sibling **above** the table (right): Column settings → Refresh → Export → Create New |
| Table             | `BaseDataTable`, row height `36px` |
| Footer (in table) | Total row → records row → pagination row |
| Bulk actions      | `BaseDataTableBulkActions` replaces column titles when ≥ 1 row is selected |

### 4.2 Form pages

> Full spec: [base.forms.design.md](./components/base.forms.design.md).

| Slot | Component / rule |
|---|---|
| Page or dialog header | Title + optional description |
| Sections    | Group fields under section headers |
| Columns     | 50% container → max 2 columns of label + value; 100% container → max 3 columns; 1 column on `< md` |
| Field       | Label above input (`5px` gap), height `36px`, background `var(--c-surface-2)` |
| Validation  | Inline below field with Lucide `AlertCircle` (`14px`), color `var(--red-500)`, gap `5px`; input border `var(--red-500)`; `aria-live="polite"` |
| Footer      | Cancel (secondary, left) → Submit/Save (primary, right); Destructive far left |

### 4.3 Dialogs

> Full spec: [base.dialogs.design.md](./components/base.dialogs.design.md).

| Use | Width |
|---|---|
| Confirm action (Delete, Discard, Approve) | `400px` (`BaseConfirmDialog`) |
| Acknowledgement / alert                   | `400px` (`BaseAlertDialog`) |
| Quick form (1 input)                      | `400px` |
| Standard create / edit form               | `800px` |
| Large form / form-with-table              | `1000px` |

| Rule | Behavior |
|---|---|
| Open trigger        | Always tied to a primary action; never auto-opens |
| Esc                 | Closes (unless dirty → discard confirm) |
| Mask click          | Closes confirmations; **does not** close form dialogs (or destructive confirms) |
| Focus               | Moves to first interactive element; trapped inside dialog |
| Footer buttons      | Right-aligned, `8px` gap; primary on right; destructive far left if applicable |

### 4.4 States

Every data region must explicitly handle these four states. Use PrimeVue patterns; do not invent new ones.

| State | Trigger | Pattern |
|---|---|---|
| **Loading**   | Initial fetch or refresh | `Skeleton` rows for tables, `ProgressSpinner` for dialogs/buttons. `role="status"` + `aria-live="polite"`. Never hide the surrounding chrome (header, filters). |
| **Empty**     | Query returned zero rows | Centered `Lucide` icon (large, `var(--c-text-subtle)`), title (`text-lg`, `var(--c-text)`), description (`text-sm`, `var(--c-text-muted)`), and primary CTA if applicable. |
| **Error**     | Network or server error  | `Message severity="error"` at the top of the region with retry action; preserve any partial data already rendered. |
| **Populated** | Default success state    | The data itself; no banner or chrome change. |

Loading state never replaces error state. Error state never silently replaces empty state.

---

## 5. Quick Reference

### 5.1 Token cheat sheet

```
Background        var(--c-bg)
Card / panel      var(--c-surface)        radius var(--radius-lg)   shadow var(--shadow-sm)   padding 20px
Hover surface     var(--c-surface-2)
Text              var(--c-text)
Muted text        var(--c-text-muted)
Border            var(--c-border)
Primary action    var(--c-primary)        contrast var(--c-primary-contrast)
Selected          var(--c-highlight-bg) / var(--c-highlight-fg)
Focus ring        var(--c-focus-ring)
Success / Warn / Danger / Info  →  var(--c-success|warn|danger|info) + matching -bg
```

### 5.2 Component cheat sheet

| Need | Use | Spec |
|---|---|---|
| Button (Primary / Cancel / Destructive) | PrimeVue `Button` — `10px 20px` / `14px` / `600`, icon gap `5px`, icon `14px` | [§3.2](#32-buttons) |
| Input              | PrimeVue `InputText`, `Textarea`, `Select`, `InputNumber`, `Password`, `InputSwitch` | [base.forms](./components/base.forms.design.md) |
| Search field       | `InputText` with Lucide `Search` icon (left, always) | [base.forms](./components/base.forms.design.md) |
| Date field         | `BaseDatePicker` with Lucide `Calendar` icon (right, always) | [base.forms](./components/base.forms.design.md) |
| Table              | `BaseDataTable` (filter bar + action column outside, total row above pagination) | [base.data-table](./components/base.data-table.design.md) |
| Filter bar         | `BaseTableFilterBar` | [base.data-table-filters](./components/base.data-table-filters.design.md) |
| Action column      | PrimeVue `Button` row: Column settings → Refresh → Export → Create New | [base.data-table-actions](./components/base.data-table-actions.design.md) |
| Card               | PrimeVue `Card` or `<div>` with `--c-surface` + `--radius-lg` + `--shadow-sm` + `padding: 20px` | [§3.4](#34-chips-cards-dividers) |
| Chip               | PrimeVue `Chip`, background `--c-surface`, border `--c-border` | [§3.4](#34-chips-cards-dividers) |
| Divider            | PrimeVue `Divider`, color `--c-border` | [§3.4](#34-chips-cards-dividers) |
| Dialog             | PrimeVue `Dialog` / `BaseConfirmDialog` / `BaseAlertDialog` — `400` / `800` / `1000` | [base.dialogs](./components/base.dialogs.design.md) |
| Toast              | PrimeVue `Toast` + `ToastService` | [§4.4](#44-states) |
| Icon               | Lucide, `14px` default | [§3.6](#36-icons) |

### 5.3 Layout cheat sheet

```
Authenticated routes  → LayoutDefault  (Sidebar | Appbar / Breadcrumb / Content)
/login, /403, /*      → LayoutBlank
Sidebar               → fixed left, full height, 260px
Appbar                → starts right of sidebar, NEVER full width across top
Page content          → padding p-6, max-width 1240px
Breadcrumb            → set per page via useBreadcrumb().setPageItems(...)
```

### 5.4 Accessibility checklist

- [ ] WCAG 2.1 AA contrast (Aura defaults preserved).
- [ ] Visible focus ring on every interactive element (`--c-focus-ring`).
- [ ] Icon-only buttons have `aria-label`.
- [ ] Form labels above inputs; errors `aria-live="polite"`.
- [ ] Loading regions `role="status"`.
- [ ] Tab reaches everything; Enter submits; Esc closes dialogs.

### 5.5 Pre-ship checklist

- [ ] `base.design.md` consulted first.
- [ ] Every element maps to a canonical component in `COMPONENTS.md`.
- [ ] Every value resolves to a `--p-*`, `--c-*`, `--s-*`, `--radius-*`, or `--shadow-*` token (or a Tailwind utility that does).
- [ ] No hardcoded hex, px, ms, or raw rem literals.
- [ ] New tokens, if any, start with `--` and resolve to canonical tokens.
- [ ] PascalCase components; `util-*` utilities; `--kebab-case` tokens.
- [ ] Sidebar full-height; appbar starts to its right (not full-width).
- [ ] Forms: labels above inputs; date fields show calendar icon; search fields show search icon.
- [ ] Tables: total row above pagination; amount columns right-aligned.
- [ ] All four states (loading / empty / error / populated) handled.
- [ ] Icons are Lucide.
- [ ] If a screenshot was provided: layout matches; implementation uses tokens + components only.
- [ ] Page is documented in `design-guidelines/pages/` and listed in `PAGES.md`.
