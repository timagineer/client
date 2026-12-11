# BT-3734 — Transaction Details New UI
## Edit Transaction modal for Insurance Payments & Adjustments

**Jira:** https://icanotes.atlassian.net/browse/BT-3734
**Reporter:** Ribhu Maity
**Created:** 2026-12-08
**Status:** Open
**Prototype:** Not started — awaiting PM clarification

> **Note:** BT-3783 was merged into BT-3734 and deleted. BT-3734 is the canonical ticket.

---

## ⚠ Ticket Relationship — Read Before Building

**BT-3734 is source of truth for the UI.** The split between BT-3734 and BT-3523 is frontend/backend — not Phase 1/Phase 2.

| Ticket | Owns | Ships |
|--------|------|-------|
| **BT-3734** | **Frontend** — Edit Transaction modal UI, feature flag, permission, action logging. Only Posted Date editable initially (only field current backend supports). | First |
| **BT-3523** | **Backend** — data layer for editing all fields: Amount, Payment Date, Source, Reference #, Description. Redistribution logic, report impacts. | After BT-3734 |

Once both ship, full edit experience is live. BT-3523 v005 prototype already shows that end state.

**Entry point (from BT-3783):** Account Ledger → expand service code → expand payment details → pencil icon next to refund/reverse button.

**Gap to flag:** BT-3523 v005 uses a "Details" button as entry point. BT-3734 specifies a pencil icon. Pencil is the agreed spec — reconcile in v006.

**Recommendation:** Add v006 to BT-3523 showing Phase 1 state (only Posted Date editable, rest locked) using the pencil icon entry point per BT-3734.

**Before building — also check:**
- `https://client.timagineer.com/auth/ica/Wardens/BT-2704/index-001.html`

---

## What This Is

## What This Is

New "Edit Transaction" modal in the Account Ledger. Entry point: pencil icon
next to the refund/reverse button on an expanded insurance payment or adjustment row.

**This story only makes Posted Date editable.** All other fields display read-only.
BT-3523 handles making remaining fields editable.

---

## Gates

**Feature flag** `edit_insurance_transactions`
→ If OFF: pencil icon does not appear. User never sees the modal.

**Permission** "Edit Transactions in the Account Ledger"
→ If OFF: modal opens fully read-only, Save disabled
→ Tooltip on Save: "You do not have permission to Edit Transactions in the Account Ledger. Please contact your administrator."
→ Enabled by default for all roles/users with Account Ledger access
→ Admins can disable per role

---

## Modal: "Edit Transaction"

### Insurance Payment — fields (all read-only except Posted Date)
| Field | Editable |
|-------|----------|
| Transaction Type: Insurance Payment | ✗ |
| Amount | ✗ |
| Select Insurance | ✗ |
| Next Responsibility (dropdown) | ✗ |
| Date (payment date) | ✗ |
| **Posted Date** | **✓ this story** |
| Transaction Code: Account Payment | ✗ |
| Reference Number | ✗ |
| Source | ✗ |
| Service Code / Description / Date of Service | ✗ |
| Charge Amount, Current Balance (Ins / Client) | ✗ |
| New Balance (Ins / Client) | ✗ |
| Notes | ✗ |

### Insurance Adjustment — fields (all read-only except Posted Date)
| Field | Editable |
|-------|----------|
| Transaction Type: Insurance Payment | ✗ |
| Amount | ✗ |
| Group Code | ✗ |
| Reason Code | ✗ |
| Select Insurance | ✗ |
| Next Responsibility | ✗ |
| Date (payment date) | ✗ |
| **Posted Date** | **✓ this story** |
| Transaction Code | ✗ |
| Reference Number | ✗ |
| Source | ✗ |
| Service Code / Description / Date of Service | ✗ |
| Charge Amount, Current Balance (Ins / Client) | ✗ |
| New Balance (Ins / Client) | ✗ |
| Notes | ✗ |

---

## Modal Behavior

- Save is primary button, Enter activates
- No backdrop dismiss, no Esc — explicit-save pattern
- If no field changed: Save closes silently (no toast, no log)
- Posted Date validation: required, valid date format
- After successful save: modal closes, toast "Transaction updated successfully."
- Cancel / X: discard unsaved changes, no confirmation prompt

---

## Open Questions for PM

1. **Two modal variants** — same modal container or separate flows for Payment vs Adjustment? Ticket implies same modal title "Edit Transaction" but slightly different field sets. Does a tab/toggle distinguish them, or does the system know the type and shows the right fields automatically?

2. **New Balance calculation** — is this computed live when Posted Date changes (seems unlikely), or just displayed from current state?

3. **Account Ledger entry point** — the pencil appears next to "refund/reverse" on the expanded payment row. Where exactly in the UI hierarchy? Screenshot in Jira shows the layout — need to confirm mock fidelity expected.

4. **Action log** — story says "logs each edit in the action logs." What does the log entry look like? Is that in scope for the prototype to show, or just backend?

5. **Posted Date specifically** — when edited, does the amount recalculate, or is Posted Date purely a date stamp with no downstream effect in this story?

6. **Jira screenshots** — two images attached (image-20261208-123034.png, image-20261208-170255.png) show the existing UI. Review before building.

---

## Reference Prototype

BT-3523 `index-005.html` — existing "Edit insurance payment/adjustment" prototype.
Same modal pattern, field components, and permission/save behavior. Use as template.

Path: `auth/ica/Wardens/BT-3523/index-005.html`
