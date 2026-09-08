# Financial / Commercial Checklist

Use when the system handles prices, obligations, invoices, credits, payouts, balances, or other economic facts.

- [ ] Economic commitment point is explicit
- [ ] Cost, sale price, tax, discounts, contribution, and margin are distinct where relevant
- [ ] Historical pricing is snapshotted or otherwise immutable
- [ ] Accounting documents are separate from operational orders where appropriate
- [ ] Corrections use adjustments/credits rather than silent mutation
- [ ] Money precision and rounding are defined
- [ ] Payment allocation/partial payment behavior is defined
- [ ] Cost/margin visibility is permission-scoped
- [ ] Retry/idempotency prevents duplicate liabilities/payments
- [ ] Legal/accounting/tax assumptions are marked for external validation when needed
