# GLOSSARY.md — Domain & Terminology Reference

Shared vocabulary for Back Office V2. When designers, PMs, and developers use the same words for the same things, the mockups, tickets, and code line up.

---

## Product

| Term | Meaning |
|---|---|
| **Back Office** | The internal admin surface for staff. Distinct from the customer-facing product. |
| **V2** | The PrimeVue-based rewrite of Back Office. Supersedes the legacy "V1" (Bootstrap-era) app. |
| **Module** | A top-level area of the app, mapped to a sidebar section. Examples: Dashboard, Users, Settings, Reports. |
| **Page** | A routed view within a module. Each page has a spec in `design-guidelines/pages/<module>/`. |
| **Screen** | Designer-facing synonym for "page." Prefer "page" in code and specs. |

## Design System

| Term | Meaning |
|---|---|
| **Canonical component** | A component listed in `COMPONENTS.md`. The only approved implementation for its role. |
| **Canonical token** | A root-level design token defined in `base.design.md` (e.g. `--color-primary-500`, `--space-md`). |
| **Component-scoped token** | A token prefixed with a component short name (e.g. `--btn-primary-bg`) that resolves to a canonical token. |
| **Utility class** | A single-purpose class prefixed `util-` (e.g. `util-flex-center`). |
| **Layout shell** | `AppLayout.vue` (authenticated) or `AuthLayout.vue` (public). Hosts the page's `<router-view>`. |
| **Foundation** | A design primitive that is not itself a component: color, spacing, typography, breakpoints, motion. |

## Users & Access

| Term | Meaning |
|---|---|
| **User** | A person with credentials to access Back Office. |
| **Role** | A named bundle of permissions assigned to users (e.g. Admin, Support, Read-only). |
| **Permission** | A single authorizable action (e.g. `users.create`, `reports.view`). |
| **Organization** | The tenant/company context a user belongs to. |
| **Workspace** | A scoped area within an organization. Optional second-level grouping. |
| **Session** | An active authenticated browser context. Managed by `src/services/auth`. |

## Data & UI Patterns

| Term | Meaning |
|---|---|
| **Metric** | A single headline number rendered via `MetricCard` (e.g. "1,284 active users"). |
| **KPI** | Synonym for metric when displayed on a dashboard. |
| **Record** | A single row/entity in a `DataTable`. |
| **Detail view** | A page that shows one record in full (e.g. `/users/:id`). |
| **Empty state** | The UI shown when a list or view has no content. Rendered via `EmptyState`. |
| **Toast** | A transient non-blocking notification, top-right. |
| **Drawer** | A side-anchored overlay panel. Used for secondary forms and details without leaving the page. |
| **Dialog** | A centered modal overlay. Used for confirmations and short focused tasks. |

## Engineering

| Term | Meaning |
|---|---|
| **Composable** | A reusable Vue 3 `use*` function in `src/composables/`. |
| **Store** | A Pinia store in `src/store/`. One store per domain concept. |
| **Service** | An API client or integration in `src/services/`. Stateless. |
| **Spec** | A Markdown file in `design-guidelines/` describing a component or page. |

## Acronyms

| Acronym | Expanded |
|---|---|
| **BO** | Back Office |
| **DS** | Design System |
| **a11y** | Accessibility |
| **WCAG** | Web Content Accessibility Guidelines |
| **SemVer** | Semantic Versioning |
| **KPI** | Key Performance Indicator |
| **RBAC** | Role-Based Access Control |
| **SSO** | Single Sign-On |

---

## Rules

- New domain terms are added here **before** they appear in a page spec or UI copy.
- If two terms mean the same thing, pick one as canonical and list the other as a synonym (with a "prefer …" note).
- Keep definitions to one or two sentences. Long explanations belong in the relevant spec, not here.
