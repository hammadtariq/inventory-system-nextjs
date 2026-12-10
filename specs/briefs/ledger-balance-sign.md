# Ledger balance direction for refunds, sale returns and payments (existing feature, regression coverage)

Roles: ADMIN (admin@trs.com); EDITOR (warehouse@trs.com, sales@trs.com). Test data: "Drift Warehouse Demo" org.

Area and risk tier: ledger, high (rule 1 in `.qa/business-context.md`, "Ledger balances are right").

Why it matters: a customer statement whose row Balance disagrees with its Total Balance makes the owner
chase a customer for the wrong amount, or refund money twice. The bug fixed in PR #264 showed a 1,80,000
refund on -10,91,566.43 as -9,11,566.43 on the row, while Total Balance showed -12,71,566.43.

Acceptance criteria (required business behaviour; verified against the implementation):

1. Refund: recording an amount refund to a customer lowers their balance by the refund amount. The
   refund's own Balance on the customer statement equals the Total Balance straight after it.
2. Sale return: returning goods from an approved sale raises the customer's balance by the value of the
   returned goods, and the return's Balance on the statement equals the Total Balance straight after it.
3. Customer payment: a cash, online or cheque payment from a customer raises their balance by the amount,
   on both the row and the Total Balance.
4. A customer's first-ever entry starts from 0 (a first refund of 25 shows -25).
5. Supplier side: a payment to a supplier lowers its balance; an entry against a supplier with any other
   payment type follows the same direction as the supplier's Total Balance.
6. Later entries carry on from the corrected balance; the statement export shows the same Balance values.

Business rules and invariants:

- Customer balance: sales approved − ; payments received + ; sale returns + ; refunds − .
- On every statement, the newest row's Balance equals the Total Balance.
- A refund is either the full amount of one sale, or a discount on part of it (for example 200 back on a
  1,000 sale). It is never more than the sale (client, 2026-11-06; see Decisions).

Dirty paths to cover (each with its business reason):

- Refund on a customer with no history: the first balance must have the right sign.
- Refund then sale return then payment: each row's Balance and the Total Balance agree after every step.
- Partial (discount) refund after a full sale: the balance moves by the discount only.
- Refund through the API with a payment type the business doesn't use: refused, nothing recorded.
- Statement export after a refund: the accountant's file shows the same balances as the screen.

Implementation notes (from reading the code, 2026-11-13):

- Refunds go through `POST /api/ledger/createPayment` with only `customerId`, `paymentType: REFUND`,
  `spendType: CREDIT` (`pages/ledger/refund.js`). Sale returns go through `createLedgerPayment` with
  `INVENTORY_RETURN` (`pages/api/sales/returns/index.js`). Both store the row balance with
  `computeEntryDelta` (`lib/ledger.js`), the same rule as the Total Balance (`customerSumQuery`).
- Customer-only cash payments and supplier-only refunds/returns can only be made through the API; the
  screens always send Pay To / Pay By for payments.
- A refund isn't linked to a sale, so nothing stops a refund larger than any sale (open question below).
- The stored row balance is computed from all entries, not date order: a backdated refund shows a balance
  that includes later entries. Same gap as the backdated purchase (D11 in `specs/purchase-orders.md`).
- Two refunds for one customer at the same moment can store overlapping balances (no lock), as with
  purchase approvals (D11, #220).

## Decisions

| Question                                                                                   | Answer                                                                                                              | Who                      | Date       |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------- | ------------------------ | ---------- |
| Is the refund fix behaving correctly in production, and do old rows need repairing?        | Client confirmed the refund works correctly and no production changes are needed.                                   | client, via Hammad Tariq | 2026-11-06 |
| The app accepts a refund of any amount. Should that be allowed?                            | Refunds are the full amount of one sale, or a discount on part of it (e.g. 200 of 1,000). Never more than the sale. | client, via Hammad Tariq | 2026-11-06 |
| Should supplier-only entries follow the same direction rule as the supplier Total Balance? | Yes; fixed in PR #264.                                                                                              | Hammad Tariq             | 2026-11-03 |

Open questions for the owner:

- Should the app refuse a refund larger than the sale it refers to? Today a refund isn't tied to a sale and
  any amount is accepted. The client describes practice, not a rule the app must enforce.
- Backdated refunds and returns: should their row Balance follow date order (as decided for purchases on
  2026-10-21)? Today it doesn't.

Out of scope: repairing rows stored before the fix (client: not needed); sale approval and purchase
approval balances (covered in `specs/purchase-orders.md` and the sales plan); who may record refunds or
sale returns (permissions, planned with sales).
