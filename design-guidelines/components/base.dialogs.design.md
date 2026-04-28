# base.dialogs.design.md — Dialogs

**Scope:** Modal surfaces in Back Office V2 — confirmations, alerts, and forms in dialogs.
**Primitive:** PrimeVue `Dialog`.
**Wrappers:**
- `BaseConfirmDialog` (`src/shared/components/BaseConfirmDialog.vue`) — two-action confirmation.
- `BaseAlertDialog` (`src/shared/components/BaseAlertDialog.vue`) — one-action acknowledgement.
**See also:** [base.design.md §3.1](../base.design.md) (dialog widths) · [base.forms.design.md](./base.forms.design.md) · [base.design.md §3.2](../base.design.md) (button variants)

---

## 1. Width Decision

| Width  | Use for | Component |
|---|---|---|
| **`400px`**  | Confirm action (Delete, Discard); single-input quick form. **Minimum modal width** — never narrower. | `BaseConfirmDialog`, `BaseAlertDialog`, narrow PrimeVue `Dialog` |
| **`800px`**  | Standard create / edit form (most CRUD)             | PrimeVue `Dialog` |
| **`1000px`** | Large form, form-with-table, side-by-side fields    | PrimeVue `Dialog` |

Choose by content density, not visual preference. If the form spills past `1000px`, it should be a full page, not a dialog.

---

## 2. Visual Specification

| Property | Value |
|---|---|
| Background       | `var(--c-surface)` |
| Border           | `1px solid var(--c-border)` |
| Border radius    | `var(--radius-xl)` |
| Shadow           | `var(--shadow-xl)` |
| Overflow         | `hidden` |
| Header padding   | `16px 20px`, bottom border `1px solid var(--c-border)` |
| Header title     | `16px`, weight `600`, color `var(--c-text)` |
| Header close `×` | Lucide `X` (`16px`), color `var(--c-text-muted)`; hover `var(--c-text)` |
| Body padding     | `16px 20px` |
| Body font size   | `13px` (`text-sm`), color `var(--c-text)` |
| Footer           | Padding `12px 20px`, background `var(--c-surface-2)`, top border `1px solid var(--c-border)` |
| Footer buttons   | Right-aligned, `8px` gap; primary on the right |
| Mask             | Black `0.5` alpha (PrimeVue default) |

---

## 3. BaseConfirmDialog — Two-Action Confirmation

Use for every yes/no decision: Confirm/Cancel, Delete/Cancel, Approve/Reject, Save/Discard.

### Rules

- **Primary action carries the real verb** — `Delete`, `Reject`, `Approve`. Never `OK`.
- **Destructive actions** use the `danger` button variant (background `var(--c-danger)`, see [base.design.md §3.2](../base.design.md)).
- **Disable dismiss-on-mask** for destructive confirmations — require an explicit click.
- **Initial focus**: Cancel for destructive actions; primary for constructive actions.
- Localize action labels via i18n.
- Show a `BaseToast` with `severity="success"` after the confirmed action resolves.

### Layout

| Slot | Content |
|---|---|
| Header  | Title (e.g. "Delete deposit request"), localized |
| Body    | Single short paragraph stating the consequence (e.g. "This will permanently delete the request. This cannot be undone.") |
| Footer  | `Cancel` (secondary) → primary action button (with verb) |

### Pattern

```vue
<BaseConfirmDialog
  v-model:is-visible="confirmOpen"
  :title="t('depositRequests.confirmReject.title')"
  :message="t('depositRequests.confirmReject.message')"
  :primary-label="t('global.labels.reject')"
  primary-severity="danger"
  :primary-loading="isRejecting"
  @confirm="handleReject"
/>
```

A composable `useConfirm()` is preferred for one-shot confirms; mount the component locally with `v-model:is-visible` only for page-flow scenarios.

### Do / Don't

✅ Use the real verb on the primary button.
✅ Disable mask-close on destructive confirms.
✅ Toast on success; surface error inline if the action fails.
❌ Don't use for simple info notices — that's `BaseAlertDialog`.
❌ Don't stack a confirm dialog inside another dialog.
❌ Don't label the primary button "OK" or "Yes".

---

## 4. BaseAlertDialog — Single-Action Acknowledgement

Use to notify the user of a state they need to acknowledge — no decision required.

### When to use

- Non-recoverable error needing explicit acknowledgement (e.g. session expired, permission revoked).
- A compliance / permission notice that must be read.

For transient feedback, use a toast. For yes/no decisions, use `BaseConfirmDialog`.

### Rules

- **One button.** Label is an acknowledgement verb (`OK`, `Understood`, `Got it`), localized.
- **Severity** drives the icon + accent: `info`, `success`, `warn`, `error` — maps to `var(--c-info|success|warn|danger)` and PrimeVue message tokens.
- **Icon**: Lucide — `Info`, `CheckCircle2`, `AlertTriangle`, `XCircle` (`20px`), color matches severity.
- Closes on Esc and on the acknowledgement click.

### Layout

| Slot | Content |
|---|---|
| Header  | Severity icon + title |
| Body    | Single paragraph; do not include action links that navigate away |
| Footer  | Single button right-aligned |

### Do / Don't

✅ One button. Acknowledgement verb. Localized.
❌ Don't add secondary links ("Learn more") that take the user away — send them after the user dismisses, or use `BaseConfirmDialog` with two actions instead.
❌ Don't use this for actions the user can take from inside the dialog — that's a confirm or a form dialog.

---

## 5. Form Dialogs (PrimeVue `Dialog`)

Use raw PrimeVue `Dialog` (no `Base*` wrapper) for create / edit forms.

### Layout

| Slot | Content |
|---|---|
| Header  | Title (e.g. "New segment") + close button (`×`) |
| Body    | Form contents — follows [base.forms.design.md](./base.forms.design.md). Column count follows the dialog width: `400` → 1 col, `800` → up to 2 cols, `1000` → up to 3 cols. |
| Footer  | `Cancel` (secondary, left) → `Save` / `Create` (primary, right). Destructive (e.g. `Delete`) far left if applicable. |

### Behavior

| Behavior | Rule |
|---|---|
| **Open trigger**     | Always tied to a primary action (e.g. Create New); never auto-opens. |
| **Esc**              | Closes — but if the form is dirty, route through a discard confirm. |
| **Mask click**       | Closes confirmations; **does not** close form dialogs. |
| **Initial focus**    | First interactive element (usually the first input). |
| **Focus trap**       | PrimeVue handles — verify after any custom slot. |
| **Submit on Enter**  | Only when focus is on a single-line input. Disable in textareas. |
| **Loading**          | Disable the form and show `loading` state on the primary button. |
| **Server error**     | Inline `Message severity="error"` at the top of the dialog body; preserve form state. |

---

## 6. Drawers

For flows that benefit from preserving the page context underneath (e.g. row detail), use PrimeVue `Drawer` instead of `Dialog`. Drawer rules mirror dialogs (header / body / footer) but anchor to the right edge by default. For row-detail in a list, prefer `BaseDataTableInspector` (see [base.data-table.design.md §6](./base.data-table.design.md)).

---

## 7. Accessibility

- Each dialog has `role="dialog"`, `aria-modal="true"`, `aria-labelledby` (header id), and `aria-describedby` (body id).
- Focus trap on open; restore focus to the trigger on close.
- Esc closes (with confirm if dirty).
- All buttons have explicit text labels (or `aria-label` for the close `×`).

---

## 8. Quick Reference

| Need | Use | Width |
|---|---|---|
| Confirm a destructive action          | `BaseConfirmDialog` (severity `danger`) | `400` |
| Confirm a constructive action         | `BaseConfirmDialog`                     | `400` |
| Acknowledge an error / notice         | `BaseAlertDialog`                       | `400` |
| Single-input quick form               | PrimeVue `Dialog`                       | `400` |
| Standard create / edit form           | PrimeVue `Dialog`                       | `800` |
| Large form, form-with-table           | PrimeVue `Dialog`                       | `1000` |
| Anything denser than `1000`           | Full page route                         | — |

---

## 9. Do / Don't

✅ Pick width by content density: `400` → `800` → `1000`.
✅ Confirm dialogs use the real verb on the primary button.
✅ Destructive confirms disable mask-close and start focus on Cancel.
✅ Form dialogs disable mask-close; require explicit Cancel.
✅ Toast on success; inline error message in the dialog body on failure.
❌ Don't go below `400px` width.
❌ Don't stack dialogs (open another from inside an open one); resolve the first one first.
❌ Don't add navigating links inside `BaseAlertDialog`.
❌ Don't use a dialog for what a toast can deliver (transient feedback).
❌ Don't auto-close form dialogs on success without a clear toast — the user must understand what happened.
