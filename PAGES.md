# PAGES.md — Page Catalog

Authoritative index of every routed page in Back Office V2, grouped by module. Source of truth: `src/router/index.ts` + `src/router/routes.{finance,player-management,reports}.ts` on branch `epic/GP-5747-fe-back-office-version-2`.

Page specs describe layout, component composition, states, and behavior. They **do not** redefine tokens or components — those live in `base.design.md` and `COMPONENTS.md`.

**Patterns.** Every list or report page in this catalog inherits the [list/report page pattern](design-guidelines/pages/_patterns/list-page.md) — layout shell, filter bar + action column above the table, records row, pagination row. Per-page specs under that pattern stay short and describe only what is unique to the page (columns, filters, row actions, dialogs, aggregates).

**Base specs.** Page specs reference these focused base files for component behavior:

- [base.design.md](design-guidelines/base.design.md) — tokens, layout shell, buttons
- [base.data-table.design.md](design-guidelines/components/base.data-table.design.md) — tables
- [base.data-table-filters.design.md](design-guidelines/components/base.data-table-filters.design.md) — filter bars
- [base.data-table-actions.design.md](design-guidelines/components/base.data-table-actions.design.md) — action columns
- [base.forms.design.md](design-guidelines/components/base.forms.design.md) — forms, fields, label/value pairs
- [base.dialogs.design.md](design-guidelines/components/base.dialogs.design.md) — dialogs

---

## Root

| Name | Route | Layout | View | Spec |
|---|---|---|---|---|
| Home | `/` | default | `features/home/HomeView.vue` | [pages/home/home.md](design-guidelines/pages/home/home.md) |
| Login | `/login` | blank | `features/login/LoginView.vue` | [pages/auth/login.md](design-guidelines/pages/auth/login.md) |
| Forbidden | `/403` | blank | `features/errors/ForbiddenView.vue` | [pages/errors/forbidden.md](design-guidelines/pages/errors/forbidden.md) |
| Not Found | `*` | blank | `features/errors/NotFoundView.vue` | [pages/errors/not-found.md](design-guidelines/pages/errors/not-found.md) |

## Finance

| Name | Route | View | Spec |
|---|---|---|---|
| Payment Segments | `/payment-segments` | `features/payment-segments/PaymentSegmentsView.vue` | [pages/finance/payment-segments.md](design-guidelines/pages/finance/payment-segments.md) |
| Deposit Requests | `/deposit-requests` | `features/deposit-requests/DepositRequestsView.vue` | [pages/finance/deposit-requests.md](design-guidelines/pages/finance/deposit-requests.md) |
| Withdrawal Requests | `/withdrawal-requests` | `features/withdrawal-requests/WithdrawalRequestsView.vue` | [pages/finance/withdrawal-requests.md](design-guidelines/pages/finance/withdrawal-requests.md) |
| Mgate Merchant Account | `/mgate-merchant-account` | `features/mgate-merchant-account/MgateMerchantAccountView.vue` | [pages/finance/mgate-merchant-account.md](design-guidelines/pages/finance/mgate-merchant-account.md) |
| Komp Requests — Real Wallet | `/komp-requests/real-wallet` | `features/komp-requests/real-wallet/RealWalletView.vue` | [pages/finance/komp-real-wallet.md](design-guidelines/pages/finance/komp-real-wallet.md) |
| Game Credit (tabbed) | `/game-credits/:tab` (`transactions`, `topups`, `bets`) | `features/game-credit/GameCreditView.vue` | [pages/finance/game-credit.md](design-guidelines/pages/finance/game-credit.md) |

## Player Management

**Pattern.** All Player Detail sub-pages follow the [player layout pattern](design-guidelines/pages/_patterns/player-layout.md) — nav rail on the left, tab bar at the top of the right section (aligned with the nav rail's top edge), metrics strip below the tab bar, page content below the metrics. Sub-page specs reference that pattern and only describe what is unique (columns, fields, dialogs).

### Player List

| Name | Route | View | Spec |
|---|---|---|---|
| Players | `/players` | `features/players/PlayersView.vue` | [pages/player-management/players.md](design-guidelines/pages/player-management/players.md) |

### Player Detail Shell

| Name | Route | View | Spec |
|---|---|---|---|
| Player Detail | `/players/:playerId/:module/:submodule` | `features/players/[playerId]/PlayerView.vue` | [pages/player-management/player.md](design-guidelines/pages/player-management/player.md) |

### General Tab

| Name | Route suffix | View | Spec |
|---|---|---|---|
| Player Info | `/general/player-info` | `PlayerGeneralPlayerInfoView.vue` | [player-general-player-info.md](design-guidelines/pages/player-management/player-general-player-info.md) |
| Privacy Info | `/general/privacy-info` | `PlayerGeneralPrivacyInfoView.vue` | — |
| Verification | `/general/verification` | `PlayerGeneralVerificationView.vue` | — |
| Notes | `/general/player-notes` | `PlayerGeneralPlayerNotesView.vue` | [player-general-player-notes.md](design-guidelines/pages/player-management/player-general-player-notes.md) |
| Email | `/general/email` | `PlayerGeneralEmailView.vue` | — |
| SMS | `/general/sms` | `PlayerGeneralSmsView.vue` | — |
| Player IDs | `/general/player-ids` | `PlayerGeneralPlayerIdsView.vue` | — |

### Wallets Tab

| Name | Route suffix | View | Spec |
|---|---|---|---|
| Wallets | `/wallets/wallets` | `PlayerWalletsView.vue` | — |
| Manual Adjustment | `/wallets/manual-adjustment` | `PlayerWalletsManualAdjustmentView.vue` | — |
| Bonuses | `/wallets/bonuses` | `PlayerWalletsBonusesView.vue` | — |
| VIP Exp | `/wallets/vip-exp` | `PlayerWalletsVipExpView.vue` | — |

### Reports Tab

| Name | Route suffix | View | Spec |
|---|---|---|---|
| Transaction | `/reports/transaction` | `PlayerReportsTransactionView.vue` | — |
| Deposit | `/reports/deposit` | `PlayerReportsDepositView.vue` | — |
| Withdraw | `/reports/withdraw` | `PlayerReportsWithdrawView.vue` | — |
| Bonuses | `/reports/bonuses` | `PlayerReportsBonusesView.vue` | — |
| Sports Bets | `/reports/sports-bets` | `PlayerReportsSportsBetsView.vue` | — |
| Casino Bets | `/reports/casino-bets` | `PlayerReportsCasinoBetsView.vue` | — |
| Referral | `/reports/referral` | `PlayerReportsReferralView.vue` | — |
| Activities | `/reports/activities` | `PlayerReportsActivitiesView.vue` | — |
| Login Sessions | `/reports/login-sessions` | `PlayerReportsLoginSessionsView.vue` | — |
| KPI | `/reports/kpi` | `PlayerReportsKpiView.vue` | — |

### Settings Tab

| Name | Route suffix | View | Spec |
|---|---|---|---|
| Payment Limits | `/settings/payment-limits` | `PlayerSettingsPaymentLimitsView.vue` | — |
| Payment Segments | `/settings/payment-segments` | `PlayerSettingsPaymentSegmentsView.vue` | — |
| Settings History | `/settings/settings-history` | `PlayerSettingsSettingsHistoryView.vue` | — |
| Segments | `/settings/segments` | `PlayerSettingsSegmentsView.vue` | — |

### Standalone

| Name | Route | View | Spec |
|---|---|---|---|
| Messaging | `/messaging` | `features/messaging/MessagingView.vue` | [pages/player-management/messaging.md](design-guidelines/pages/player-management/messaging.md) |

## Reports — Sportsbook

| Name | Route | View | Spec |
|---|---|---|---|
| Sports Bet Report | `/sportsbook/sports-bet-report` | `features/sportsbook/sports-bet-report/SportsBetReportView.vue` | [pages/reports/sportsbook/sports-bet-report.md](design-guidelines/pages/reports/sportsbook/sports-bet-report.md) |
| Market Type Report | `/sportsbook/market-type-report` | `features/sportsbook/market-type-report/MarketTypeReportView.vue` | [pages/reports/sportsbook/market-type-report.md](design-guidelines/pages/reports/sportsbook/market-type-report.md) |
| Sports Report | `/sportsbook/sports-report` | `features/sportsbook/sports-report/SportsReportView.vue` | [pages/reports/sportsbook/sports-report.md](design-guidelines/pages/reports/sportsbook/sports-report.md) |
| Competition Report | `/sportsbook/competition-report` | `features/sportsbook/competition-report/CompetitionReportView.vue` | [pages/reports/sportsbook/competition-report.md](design-guidelines/pages/reports/sportsbook/competition-report.md) |

## Reports — Casino

| Name | Route | View | Spec |
|---|---|---|---|
| Bet Report | `/casino/bet-report` | `features/casino/bet-report/BetReportView.vue` | [pages/reports/casino/bet-report.md](design-guidelines/pages/reports/casino/bet-report.md) |
| Game Report | `/casino/game-report` | `features/casino/game-report/GameReportView.vue` | [pages/reports/casino/game-report.md](design-guidelines/pages/reports/casino/game-report.md) |
| Provider Report | `/casino/provider-report` | `features/casino/provider-report/ProviderReportView.vue` | [pages/reports/casino/provider-report.md](design-guidelines/pages/reports/casino/provider-report.md) |
| Player Report | `/casino/player-report` | `features/casino/player-report/PlayerReportView.vue` | [pages/reports/casino/player-report.md](design-guidelines/pages/reports/casino/player-report.md) |
| Player Game Report | `/casino/player-game-report` | `features/casino/player-game-report/PlayerGameReportView.vue` | [pages/reports/casino/player-game-report.md](design-guidelines/pages/reports/casino/player-game-report.md) |
| Gaming Report | `/casino/gaming-report` | `features/casino/gaming-report/GamingReportView.vue` | [pages/reports/casino/gaming-report.md](design-guidelines/pages/reports/casino/gaming-report.md) |

## Reports — Financial

| Name | Route | View | Spec |
|---|---|---|---|
| Deposit Report | `/financial/deposit-report` | `features/financial/deposit-report/DepositReportView.vue` | [pages/reports/financial/deposit-report.md](design-guidelines/pages/reports/financial/deposit-report.md) |
| Balance Report | `/financial/balance-report` | `features/financial/balance-report/BalanceReportView.vue` | [pages/reports/financial/balance-report.md](design-guidelines/pages/reports/financial/balance-report.md) |
| Player Report | `/financial/player-report` | `features/financial/player-report/PlayerReportView.vue` | [pages/reports/financial/player-report.md](design-guidelines/pages/reports/financial/player-report.md) |
| Payment Report | `/financial/payment-report` | `features/financial/payment-report/PaymentReportView.vue` | [pages/reports/financial/payment-report.md](design-guidelines/pages/reports/financial/payment-report.md) |
| Sales Report | `/financial/sales-report` | `features/financial/sales-report/SalesReportView.vue` | [pages/reports/financial/sales-report.md](design-guidelines/pages/reports/financial/sales-report.md) |

## Reports — VIP Program

| Name | Route | View | Spec |
|---|---|---|---|
| Rakeback Report | `/vip-program/rakeback-report` | `features/vip-program/rakeback-report/RakebackReportView.vue` | [pages/reports/vip-program/rakeback-report.md](design-guidelines/pages/reports/vip-program/rakeback-report.md) |
| Player Tier Report | `/vip-program/player-tier-report` | `features/vip-program/player-tier-report/PlayerTierReportView.vue` | [pages/reports/vip-program/player-tier-report.md](design-guidelines/pages/reports/vip-program/player-tier-report.md) |
| Level-Up Bonus Report | `/vip-program/level-up-bonus-report` | `features/vip-program/level-up-bonus-report/LevelUpBonusReportView.vue` | [pages/reports/vip-program/level-up-bonus-report.md](design-guidelines/pages/reports/vip-program/level-up-bonus-report.md) |

## Reports — Standalone

| Name | Route | View | Spec |
|---|---|---|---|
| Referral Program | `/referral-program` | `features/referral-program/ReferralProgramView.vue` | [pages/reports/referral-program.md](design-guidelines/pages/reports/referral-program.md) |
| Player Bet Transactions | `/player-bet-transactions` | `features/player-bet-transactions/PlayerBetTransactionsView.vue` | [pages/reports/player-bet-transactions.md](design-guidelines/pages/reports/player-bet-transactions.md) |

---

## Rules for Page Specs

- Every page spec **must** reference `base.design.md` and the relevant component specs.
- Describe layout by composition of canonical components — never redefine tokens, never invent components.
- Specify loading, empty, and error states explicitly.
- When a screenshot exists, place it at `design-guidelines/screenshots/<page-slug>.png` and link it from the page spec.
