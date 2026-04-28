# LayoutBlank

**Source:** `src/shared/layout/blank/LayoutBlank.vue`
**References:** [base.design.md](../base.design.md)

The unauthenticated / error app shell. Selected when a route has `meta.layout: 'blank'`.

## Usage

- `/login` (LoginView)
- `/403` (ForbiddenView)
- `*` (NotFoundView)

## Composition

- No header, no sidebar, no breadcrumb.
- Full-viewport `<router-view />`.

## Rules

- The page itself is responsible for its background and centering (see `LoginView` using `bg-surface-ground` + full-screen flex).
- Language switching on blank-layout pages is handled by the page (e.g. `LoginLanguageSwitcher`), not by the shell.

## Do / Don't

✅ Use for any route that must not expose authenticated navigation.
❌ Don't reintroduce navigation elements inside blank-layout pages.
