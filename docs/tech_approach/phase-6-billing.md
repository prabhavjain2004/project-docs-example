# Tech Phase 6: Billing and payments

## Tech_6.1 Money
- **Tech_6.1.1** `bigint` minor units. Rates in basis points. One rounding helper.
- **Tech_6.1.2** [Open] Calculation order: line, discount, service charge, tax, rounding.

## Tech_6.2 Bills
- **Tech_6.2.1** `bills` and `bill_lines`, built from confirmed orders in the session.

## Tech_6.4 Payments
- **Tech_6.4.1** `recordPayment()` locks the bill, rejects overpayment and needs an idempotency key.

## Tech_6.5 Closing
- **Tech_6.5.1** Closing locks the session and refuses `paid` while an order is pending.

## Tech_6.7 Corrections
- **Tech_6.7.1** `refunds` and `adjustments` reference the closed bill and need a reason and an audit entry.
