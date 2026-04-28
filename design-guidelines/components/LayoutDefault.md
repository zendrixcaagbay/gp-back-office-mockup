# LayoutDefault

**Source:** `src/shared/layout/default/LayoutDefault.vue`
**References:** [base.design.md](../base.design.md)

The authenticated app shell. Selected when a route has `meta.layout: 'default'` (or omits `meta.layout`).

## Composition

- `LayoutDefaultHeader` — top bar.
  - `LayoutDefaultHeaderSearchBar` — global search.
  - `LayoutDefaultHeaderClock` — local time indicator.
  - `LayoutDefaultHeaderLanguage` — i18n switcher.
  - `LayoutDefaultHeaderPreferences` — theme / density preferences.
  - `LayoutDefaultHeaderUser` — account menu + sign out.
- `LayoutDefaultSidebar` — primary nav. Collapsible.
- `LayoutDefaultBreadcrumb` — populated per-page via `useBreadcrumb().setPageItems(...)`.
- `<router-view />` — scrollable page content, padded `p-6`.

```
┌── Sidebar ─┬── Header ─────────────────────────────────── ┐
│            ├── Breadcrumb ─────────────────────────────── │
│            │                                              │
│            │                <router-view />               │
│            │                                              │
└────────────┴──────────────────────────────────────────────┘
```

Sidebar is full-height on the left edge. Header starts to the right of the sidebar — it does **not** span the full viewport width. Sidebar and header share the same top edge; the sidebar is not tucked under the header.

## Rules

- Pages render their content inside `<router-view />`; they do **not** render their own breadcrumb — call `useBreadcrumb().setPageItems(items)` from `setup()` instead.
- Toast host (`BaseToast`) is mounted by `App.vue`, not by the layout.
- Header icons are PrimeVue `Button text` variants — never custom SVG anchors.
- Sidebar nav items live in the access-controlled navigation config; **do not** add items directly to the sidebar component.

## Do / Don't

✅ Use `useBreadcrumb` to set page breadcrumb items.
✅ Extend header features via header subcomponents, not by wrapping `LayoutDefaultHeader`.
❌ Don't render a sidebar or header inside a page.
❌ Don't override layout paddings per-page — wrap your content in the idiomatic `-m-6` / `p-6` pattern (see `HomeView`) if you need full bleed.
