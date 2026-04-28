# Login

**Route:** `/login` (`Login`)
**Layout:** `LayoutBlank`
**View:** `src/features/login/LoginView.vue`
**References:** [base.design.md](../../base.design.md), [LayoutBlank](../../components/LayoutBlank.md)

Unauthenticated sign-in screen.

## Layout

Centered glass-effect card on a `bg-surface-ground` background, with a decorative grid pattern behind it and a language switcher in the corner. Form fields stack vertically — label on top, input on the line below.

```
┌────────────────────────────────────────────┐
│           (grid pattern backdrop)          │
│        ┌────────────────────────┐          │
│        │          Logo          │          │
│        │        Heading         │          │
│        │        Subtitle        │          │
│        │                        │          │
│        │  Email                 │          │
│        │  [ InputText         ] │          │
│        │                        │          │
│        │  Password              │          │
│        │  [ Password          ] │          │
│        │                        │          │
│        │  (inline error)        │          │
│        │                        │          │
│        │  [      Sign in      ] │          │
│        └────────────────────────┘          │
│                       [Language switcher]  │
└────────────────────────────────────────────┘
```

## Composition

| Region | Component |
|---|---|
| Logo | Static image asset |
| Heading / subtitle | `<h1>` / `<p>` styled with Tailwind + `--p-*` tokens (`text-surface-900 dark:text-surface-0`, `text-muted-color`) |
| Field label | `<label for="…">` — `text-sm font-medium` |
| Email input | PrimeVue `InputText` (`fluid`), rendered on the line below its label |
| Password input | PrimeVue `Password` (`toggle-mask`, `:feedback="false"`, `fluid`), rendered on the line below its label |
| Inline error | `<small>` styled with `text-(--p-form-field-invalid-color)` |
| Submit | PrimeVue `Button` (`fluid`) |
| Language switcher | Page-local, composed of PrimeVue primitives |

## States

| State | Rendering |
|---|---|
| Idle | Submit disabled until both fields have content |
| Submitting | `Button loading`; inputs `disabled` |
| Invalid credentials | Inline error text under the form; fields keep values |
| Success | Navigate to `Home` |

## Do / Don't

✅ Keep the page sign-in only.
✅ Stack each field vertically — label on top, input directly below.
✅ Use PrimeVue `Password` with `toggle-mask` — never a custom show/hide control.
❌ Don't place the label inline (same row) with its input.
❌ Don't add marketing copy or imagery.
❌ Don't introduce app header or sidebar — this route uses `LayoutBlank`.
