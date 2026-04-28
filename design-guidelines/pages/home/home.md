# Home

**Route:** `/` (`Home`)
**Layout:** `LayoutDefault`
**View:** `src/features/home/HomeView.vue`
**References:** [base.design.md](../../base.design.md), [LayoutDefault](../../components/LayoutDefault.md)

Landing page for authenticated users. Embeds the GP announcements feed in an iframe that fills the content region.

## Layout

Full-bleed section that occupies the entire content area (overrides the layout's default `p-6` padding). No breadcrumb, no page title, no inner padding — the iframe is the page.

## Composition

| Region | Component |
|---|---|
| Loading overlay | PrimeVue `ProgressSpinner` on a `bg-surface-0 dark:bg-surface-900` surface |
| Announcements | Native `<iframe>` (external content) |

## States

| State | Rendering |
|---|---|
| Loading | Centered `ProgressSpinner` while the iframe is loading |
| Loaded | Iframe visible; overlay removed |

## Do / Don't

✅ Reserve this page for the announcements surface only.
❌ Don't add KPIs, widgets, or navigation here.
