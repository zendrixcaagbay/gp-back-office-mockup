# Not Found (404)

**Route:** `/:pathMatch(.*)*` (`NotFound`)
**Layout:** `LayoutBlank`
**View:** `src/features/errors/NotFoundView.vue`
**References:** [base.design.md](../../base.design.md), [LayoutBlank](../../components/LayoutBlank.md)

Catch-all for unmatched paths.

## Layout

Centered, single column: icon, heading ("404"), subtitle, primary action to return to `Home`.

## Composition

| Region | Component |
|---|---|
| Icon | PrimeIcons (e.g. `pi pi-compass`) in `text-muted-color` |
| Heading | `<h1>` with `text-2xl font-bold` |
| Subtitle | `<p>` with `text-muted-color text-sm` |
| Primary action | PrimeVue `Button` — navigates to `Home` |

## States

Single state.

## Do / Don't

✅ Offer a single clear path back to the app.
❌ Don't render app navigation — `LayoutBlank` has none by design.
