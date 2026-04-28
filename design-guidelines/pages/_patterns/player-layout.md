# Player Layout Pattern

**Applies to:** All Player Detail sub-pages — every route under `/players/:playerId/`.
**Route shape:** `/players/:playerId/:module/:submodule`
**Base layout:** `LayoutDefault`
**References:** [base.design.md](../../base.design.md), [base.forms.design.md](../../components/base.forms.design.md), [base.data-table.design.md](../../components/base.data-table.design.md), [base.data-table-filters.design.md](../../components/base.data-table-filters.design.md), [base.data-table-actions.design.md](../../components/base.data-table-actions.design.md), [base.dialogs.design.md](../../components/base.dialogs.design.md), [list-page pattern](./list-page.md), [LayoutDefault](../../components/LayoutDefault.md)

This is a **pattern**, not a page. Sub-page specs reference this file and only describe what is unique — fields, columns, row actions, dialogs. Everything structural is inherited here.

---

## 1. Layout Shell

The player detail view renders inside `LayoutDefault`. The sidebar and appbar are untouched. Inside `<router-view />`, the view renders two columns — a fixed nav rail on the left and a right section — starting at the same top edge:

```
┌── Sidebar ──┬── Appbar ─────────────────────────────────────────────────── ┐
│             ├── Breadcrumb ──────────────────────────────────────────────── │
│             │                                                                 │
│             │  ┌──── Nav rail ─────┬──── Tab bar ────────────────────────── │
│             │  │ (200px, fixed)    │  General | Wallets | Reports | Settings │
│             │  │                   ├─────────────────────────────────────── │
│             │  │  • Player Info    │  [Metrics strip — 2 rows centered]      │
│             │  │  • Privacy Info   │  ─────────────────────────────────────  │
│             │  │  • Verification   │  [Page content]  <router-view />        │
│             │  │  • Notes          │  (p-6)                                  │
│             │  │  • Email          │                                         │
│             │  │  • SMS            │                                         │
│             │  │  • Player IDs     │                                         │
│             │  └───────────────────┴─────────────────────────────────────── │
└─────────────┴──────────────────────────────────────────────────────────────── ┘
```

**Structure rules:**
- The **nav rail** (left column) and the **tab bar** (top of the right section) start at the same top edge — they are aligned siblings, not stacked.
- The nav rail is never below the tab bar or the metrics strip. It occupies the full height of the content area on the left.
- The **tab bar** sits at the top of the right section only. Content area (metrics + page content) is below the tab bar.
- Sidebar is full-height on the left — never under the appbar (see [base.design.md §2](../../base.design.md)).
- No border between the breadcrumb and the two-column layout.
- Nav rail, tab bar, metrics strip, and page content are **never rendered inside sub-page views** — they all belong to `PlayerView.vue`.

---

## 2. Nav Rail

Fixed left column, full height of the content area. Its items change when the active tab changes.

### 2.1 Items per tab

| Tab | Nav items (top → bottom) |
|---|---|
| **General** | Player Info · Privacy Info · Verification · Notes · Email · SMS · Player IDs |
| **Wallets** | Wallets · Manual Adjustment · Bonuses · VIP Exp |
| **Reports** | Transaction · Deposit · Withdraw · Bonuses · Sports Bets · Casino Bets · Referral · Activities · Login Sessions · KPI |
| **Settings** | Payment Limits · Payment Segments · Settings History · Segments |

### 2.2 Visual Specification

| Property | Value |
|---|---|
| Width | `200px` (fixed) |
| Background | `var(--c-surface)` |
| Right border | `1px solid var(--c-border)` |
| Padding | `8px 0` |
| Item height | `36px` |
| Item padding | `0 16px` |
| Font size | `13px` |
| Font weight | `400` (inactive) · `500` (active) |
| Text color | `var(--c-text-muted)` (inactive) · `var(--c-text)` (active) |
| Active item background | `var(--c-highlight-bg)` |
| Active item left border | `2px solid var(--c-primary)` |
| Hover background | `var(--c-surface-2)` |
| Hover text color | `var(--c-text)` |

Active nav item is derived from `:submodule` in the route. Clicking an item navigates to `/players/:playerId/:module/:submodule`.

**Component:** Page-local `PlayerNavRail.vue` — private to the player feature. Internally renders `<nav>` with `router-link` items.

---

## 3. Tab Bar

Horizontal bar at the top of the right section. Its top edge aligns with the top of the nav rail. Always visible — scrolling the page content does not hide it.

| Tab | `:module` value | Default `:submodule` |
|---|---|---|
| General  | `general`  | `player-info` |
| Wallets  | `wallets`  | `wallets` |
| Reports  | `reports`  | `transaction` |
| Settings | `settings` | `payment-limits` |

### Visual Specification

| Property | Value |
|---|---|
| Background | `var(--c-surface)` |
| Bottom border | `1px solid var(--c-border)` |
| Active tab indicator | `2px solid var(--c-primary)` bottom border on active `Tab` |
| Font size | `14px` |
| Font weight | `600` (active) · `400` (inactive) |
| Text color | `var(--c-text)` (active) · `var(--c-text-muted)` (inactive) |
| Tab padding | `10px 20px` |
| Height | `44px` |

Active tab is derived from `:module` in the route. Switching a tab navigates to the default `:submodule` for that tab and updates the nav rail items.

**Component:** PrimeVue `Tabs` + `TabList` + `Tab`.

---

## 4. Metrics Strip

Positioned below the tab bar, spanning the full width of the right section. Always visible — switching tabs or nav items does not hide it.

### 4.1 Metric items — 13 total, 2 centered rows

**Row 1 — 7 items**

| Metric | Tooltip | Signed |
|---|---|---|
| Available Balance | — | — |
| Requested Withdrawal | — | — |
| Total Real Money Win | — | — |
| Total Bonus Bet | — | — |
| Total Bonus Win | — | — |
| Total Bet | ✓ | — |
| Total Win | ✓ | — |

**Row 2 — 6 items**

| Metric | Tooltip | Signed |
|---|---|---|
| Profit / Loss | ✓ | ✓ |
| Total Deposit | — | — |
| Total Withdrawal | — | — |
| Deposit Less Withdrawal | ✓ | ✓ |
| Manual Correction Up | — | — |
| Manual Correction Down | — | — |

Signed metrics apply positive / negative coloring — see §4.2.

### 4.2 Visual Specification

| Property | Value |
|---|---|
| Background | `var(--c-surface-2)` |
| Bottom border | `1px solid var(--c-border)` |
| Padding | `12px 24px` |
| Row layout | `flex justify-center gap-x-6` — one `<div>` per row |
| Gap between rows | `gap-y-3` |
| **Font size** | **`10px`** — label and value |
| **Label color** | **`var(--c-text)`** |
| **Value color (default)** | **`var(--c-text)`** |
| **Value — positive or zero (signed)** | `var(--c-success)` |
| **Value — negative (signed)** | `var(--c-danger)` |
| Tooltip icon | Lucide `Info` (`10px`, `var(--c-text-muted)`), inline-right of the label |
| Separator between metrics | `1px solid var(--c-border)` vertical rule, `20px` tall, centered |

### 4.3 Metric unit markup

Each metric is a vertical stack — label above value — both centered:

```html
<div class="flex flex-col items-center gap-y-0.5">
  <span class="flex items-center gap-x-1 text-[10px] text-color">
    Total Bet
    <!-- if has tooltip: -->
    <LucideInfo :size="10" class="text-muted-color" v-tooltip.top="tooltipText" />
  </span>
  <!-- default value -->
  <span class="text-[10px] text-color">{{ formatted }}</span>
  <!-- signed positive / zero: class resolves to var(--c-success) -->
  <!-- signed negative: class resolves to var(--c-danger) -->
</div>
```

### 4.4 States

| State | Rendering |
|---|---|
| **Loading** | Replace each value with `Skeleton` (`width: 48px`, `height: 10px`) |
| **Error** | Show `—` for every value; `Message severity="error"` directly above the strip |

**Component:** Page-local `PlayerMetricsStrip.vue` — private to the player feature.

---

## 5. Page Content

Below the metrics strip, to the right of the nav rail. Padding `p-6`. Renders a nested `<router-view />` whose component changes with the active tab + nav item.

### 5.1 Route map

Full route: `/players/:playerId/:module/:submodule`. Table shows the `/:module/:submodule` suffix only.

**General**

| Nav item | Suffix | View |
|---|---|---|
| Player Info | `/general/player-info` | `PlayerGeneralPlayerInfoView.vue` |
| Privacy Info | `/general/privacy-info` | `PlayerGeneralPrivacyInfoView.vue` |
| Verification | `/general/verification` | `PlayerGeneralVerificationView.vue` |
| Notes | `/general/player-notes` | `PlayerGeneralPlayerNotesView.vue` |
| Email | `/general/email` | `PlayerGeneralEmailView.vue` |
| SMS | `/general/sms` | `PlayerGeneralSmsView.vue` |
| Player IDs | `/general/player-ids` | `PlayerGeneralPlayerIdsView.vue` |

**Wallets**

| Nav item | Suffix | View |
|---|---|---|
| Wallets | `/wallets/wallets` | `PlayerWalletsView.vue` |
| Manual Adjustment | `/wallets/manual-adjustment` | `PlayerWalletsManualAdjustmentView.vue` |
| Bonuses | `/wallets/bonuses` | `PlayerWalletsBonusesView.vue` |
| VIP Exp | `/wallets/vip-exp` | `PlayerWalletsVipExpView.vue` |

**Reports**

| Nav item | Suffix | View |
|---|---|---|
| Transaction | `/reports/transaction` | `PlayerReportsTransactionView.vue` |
| Deposit | `/reports/deposit` | `PlayerReportsDepositView.vue` |
| Withdraw | `/reports/withdraw` | `PlayerReportsWithdrawView.vue` |
| Bonuses | `/reports/bonuses` | `PlayerReportsBonusesView.vue` |
| Sports Bets | `/reports/sports-bets` | `PlayerReportsSportsBetsView.vue` |
| Casino Bets | `/reports/casino-bets` | `PlayerReportsCasinoBetsView.vue` |
| Referral | `/reports/referral` | `PlayerReportsReferralView.vue` |
| Activities | `/reports/activities` | `PlayerReportsActivitiesView.vue` |
| Login Sessions | `/reports/login-sessions` | `PlayerReportsLoginSessionsView.vue` |
| KPI | `/reports/kpi` | `PlayerReportsKpiView.vue` |

**Settings**

| Nav item | Suffix | View |
|---|---|---|
| Payment Limits | `/settings/payment-limits` | `PlayerSettingsPaymentLimitsView.vue` |
| Payment Segments | `/settings/payment-segments` | `PlayerSettingsPaymentSegmentsView.vue` |
| Settings History | `/settings/settings-history` | `PlayerSettingsSettingsHistoryView.vue` |
| Segments | `/settings/segments` | `PlayerSettingsSegmentsView.vue` |

### 5.2 Content type

| Type | References | Examples |
|---|---|---|
| **Form / detail** | [base.forms.design.md](../../components/base.forms.design.md) | Player Info, Privacy Info, Verification, Payment Limits |
| **List / report** | [list-page pattern](./list-page.md) | Transaction, Deposit, Sports Bets, Activities, Login Sessions |

Form views use the column grid from `base.forms.design.md §1`. List views inherit the full list-page pattern — filter bar + action column above the table, records row, pagination row.

---

## 6. Component Ownership

| Component | Type | Location |
|---|---|---|
| `PlayerView.vue` | Feature — page shell | `src/features/players/[playerId]/` |
| `PlayerNavRail.vue` | Feature — private | `src/features/players/[playerId]/components/` |
| `PlayerMetricsStrip.vue` | Feature — private | `src/features/players/[playerId]/components/` |
| Sub-page views | Feature — private | `src/features/players/[playerId]/:module/:submodule/` |

`PlayerNavRail` and `PlayerMetricsStrip` are domain-specific — must **not** be added to `COMPONENTS.md` or `src/shared/components/`.

---

## 7. What a sub-page spec must declare

A sub-page spec is short. It only needs:

- **Route / View** header block.
- **References** — must include this pattern file plus any page-specific components.
- **Content type** — form or list.
- **Fields / Columns** — field list for forms; column list with `type` for lists.
- **Row actions** — if list.
- **Dialogs** — if any.
- **State overrides** — only if departing from the defaults here.

Everything structural is inherited from this pattern; do not restate it.

---

## 8. Do / Don't

✅ Nav rail and tab bar top edges are aligned — both start at the same Y position.
✅ Nav rail occupies the full height of the left column — it is never below the tab bar or metrics strip.
✅ Tab bar sits at the top of the right section; content area (metrics + page) is below it.
✅ Nav rail items change when the active tab changes.
✅ Metrics strip is always visible below the tab bar — switching tabs or nav items does not hide it.
✅ Sidebar and appbar remain at the same level — sidebar full-height left, never under the appbar.
✅ Active tab → `:module`; active nav item → `:submodule`.
✅ Signed metrics (Profit / Loss, Deposit Less Withdrawal): negative → `var(--c-danger)`, positive / zero → `var(--c-success)`.
✅ All metric typography at `10px` using canonical tokens — no hardcoded hex or pixel overrides.
✅ Nav rail fixed `200px`.
✅ Feature components (`PlayerNavRail`, `PlayerMetricsStrip`) stay private — never added to `COMPONENTS.md`.
❌ Don't re-render the tab bar, nav rail, or metrics strip inside sub-page views — they belong to `PlayerView.vue` only.
❌ Don't place the metrics strip above both columns as a full-width header row.
❌ Don't stack the tab bar above the nav rail — they must be at the same top level, side by side.
❌ Don't add a second sidebar — the nav rail is the secondary navigation within the player view.
❌ Don't add new tabs or nav items outside this pattern — propose additions here first.
❌ Don't use hardcoded values — use canonical tokens throughout.
