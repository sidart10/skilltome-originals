---
name: personal-receipt-organizer
description: Organizes expenses, receipts, recurring subscriptions, and reimbursement batches with clear tax/category labels and missing-doc flags.
---

# Personal Receipt Organizer

Use this skill to turn messy receipt dumps, email statements, or credit card exports into clean monthly summaries, subscription audits, or reimbursement checklists.

## Workflow
1. Standardize every entry with `date`, `vendor`, `amount`, `currency`, `category`, `paymentMethod`, and `receiptStatus` (`attached | missing | duplicate`).
2. Group charges by clear everyday categories (`Software & AI`, `Travel`, `Food & Groceries`, `Home & Utilities`, `Health`, `Work Reimbursable`, `Subscriptions`).
3. Flag recurring charges that rose in price, duplicated within 35 days, or appear unused for human review.
4. Separate **reimbursable expenses** with submission deadline countdowns so nothing expires past policy cutoffs.
5. Never execute cancellations, payments, or expense submissions automatically — produce a reviewable table and action list.

## Normalized Expense Ledger Schema
```json
{
  "date": "YYYY-MM-DD",
  "vendor": "Example Vendor",
  "amount": 19.00,
  "currency": "USD",
  "category": "Software & AI",
  "recurring": true,
  "receiptStatus": "attached | missing | duplicate",
  "notes": "Flag if price changed vs prior month"
}
```

## Monthly Reconciliation Checklist
- [ ] Currency conversions labeled with source rate date when mixed currencies appear
- [ ] Duplicate authorizations separated from settled duplicate charges
- [ ] Missing invoices listed clearly with vendor portal names
- [ ] Totals cross-checked against statement sum before presenting
- [ ] Sensitive card digits or account numbers never echoed in full
