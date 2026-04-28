# Forbidden (403)

**Route:** `/403` (`Forbidden`)
**Layout:** `LayoutBlank`
**View:** `src/features/errors/ForbiddenView.vue`
**References:** [base.design.md](../../base.design.md), [LayoutBlank](../../components/LayoutBlank.md)

Shown when an authenticated user hits a route they don't have permission for.

## Layout

Centered, single column: icon, heading ("403"), subtitle explaining the state, primary action to return to `Home`.

## Composition

| Region | Component |
|---|---|
| Icon | PrimeIcons class (e.g. `pi pi-lock`) in `text-muted-color` |
| Heading | `<h1>` with `text-2xl font-bold` |
| Subtitle | `<p>` with `text-muted-color text-sm` |
| Primary action | PrimeVue `Button` — navigates to `Home` |

## States

Single state.

## Do / Don't

✅ Keep copy neutral — the user is authenticated but lacks permission.
❌ Don't offer a "Request access" action unless a real flow exists behind it.
