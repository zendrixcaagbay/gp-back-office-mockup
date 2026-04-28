# CLAUDE.md — Rules for Prompting Claude Design

This file tells Claude (and any AI assistant used on this repo) how to behave when producing designs, mockups, or code for Back Office V2.

---

## 1. Reading Order (Non-Negotiable)

Before generating any design or code, consult these files **in this order**:

1. **`design-guidelines/base.design.md`** — tokens, layout shell, **buttons**, chips, cards, icons, naming, accessibility, shared conventions, interaction patterns.
2. **`design-guidelines/base.<topic>.design.md`** — the focused base spec for each surface involved:
   - **`base.data-table.design.md`** — `BaseDataTable`, cells, totals/records/pagination, bulk actions, inspector, column visibility.
   - **`base.data-table-filters.design.md`** — `BaseTableFilterBar` and the legacy panel filter.
   - **`base.data-table-actions.design.md`** — action column above the table (Column settings → Refresh → Export → Create New).
   - **`base.forms.design.md`** — form fields, label/value pairs, column rules, date picker, search input, error state.
   - **`base.dialogs.design.md`** — `Dialog`, `BaseConfirmDialog`, `BaseAlertDialog`, drawer.
3. **`design-guidelines/pages/_patterns/<pattern>.md`** — if the target page fits a pattern (every list or report page uses `list-page.md`), consult it before the per-page spec.
4. **`design-guidelines/pages/<module>/<page>.md`** — the page spec, if one exists for the target page.

Also consult the root catalogs when searching:

- **`COMPONENTS.md`** — index of every canonical component, with links into the relevant base spec.
- **`PAGES.md`** — index of every documented page.
- **`GLOSSARY.md`** — domain terms, acronyms, entity names.

---

## 2. Core Rules

### 2.1 Reuse, Never Invent
- Every UI element **must** map to a component in `COMPONENTS.md`.
- If no component matches, stop and propose an addition — do not fork, rename, or reskin an existing component under a new name.
- Never create a "BlueButton", "CustomTable", or "NewCard" that visually duplicates an existing one.

### 2.2 Tokens, Not Values
- No hardcoded colors, spacing, font sizes, radii, shadows, breakpoints, or z-indices.
- Use canonical tokens from `base.design.md` §2.
- New component-scoped tokens must be prefixed (`--btn-*`, `--card-*`, `--nav-*`) and resolve to canonical tokens.

### 2.3 PrimeVue First
- Extend the matching PrimeVue component. Do not rebuild it.
- Use PrimeVue's props and slots as-designed; customize via tokens, not forked templates.

### 2.4 Naming
- Components: PascalCase (`Button.vue`, `SidebarNav.vue`).
- Utilities: `util-` prefix, kebab-case (`util-flex-center`).
- Tokens: `--kebab-case` CSS custom properties.

### 2.5 Screenshot Reproduction
When a screenshot is attached (from `design-guidelines/screenshots/` or a user message):

1. **Reproduce the layout faithfully** — element positions, grouping, order, density, hierarchy.
2. **Do not reproduce raw values** — no eyedropped colors, no measured pixels.
3. **Map every element** to a canonical component.
4. **Map every value** to a token.
5. If the screenshot shows something the system cannot express, flag it and propose a system addition. Do not improvise.

---

## 3. Prompt Response Template

When asked to build or review a page, structure the response like this:

1. **References used** — list the base + component + page specs consulted.
2. **Component mapping** — for each visible element, the canonical component that renders it.
3. **Token mapping** — for each visible value, the canonical or component-scoped token.
4. **Implementation** — the Vue/PrimeVue code.
5. **Gaps** — anything the system cannot express today, with a proposed addition.

---

## 4. What to Refuse

Refuse (or pause and flag) when asked to:

- Hardcode colors or spacing to "match the mock faster."
- Duplicate a component under a new name for a one-off variant.
- Bypass a11y requirements ("just remove the focus outline").
- Ship a page spec that conflicts with `base.design.md` without updating the base first.

The answer in all these cases: open an issue, update the guideline, then ship.

---

## 5. Quick Checklist Before Shipping

- [ ] Consulted `base.design.md` first.
- [ ] Every element is a canonical component from `COMPONENTS.md`.
- [ ] Every value is a token (no hardcoded hex/px/ms).
- [ ] Component names are PascalCase; utilities are `util-*`.
- [ ] A11y baseline from `base.design.md` §6 is met.
- [ ] If a screenshot was provided, layout matches but implementation uses tokens + components only.
- [ ] Page is documented in `design-guidelines/pages/` and listed in `PAGES.md`.
