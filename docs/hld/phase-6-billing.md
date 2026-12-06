# HLD Phase 6: Billing and payments

## HLD_6.1 Money
- **HLD_6.1.1** [Decided] Integer minor units. *Because* floating point loses money.

## HLD_6.2 Bills
- **HLD_6.2.1** [Proposed] The bill freezes at the first payment. *Because* split payments need a fixed total.

## HLD_6.4 Payments
- **HLD_6.4.1** [Decided] Payment recording is idempotent and locks the bill. *Because* two cashiers can press Pay together.

## HLD_6.5 Closing
- **HLD_6.5.1** [Decided] A session cannot close as paid while an order awaits confirmation. *Because* that order would never be billed.

## HLD_6.7 Corrections
- **HLD_6.7.1** [Decided] Corrections are new linked entries. *Because* an edited bill cannot be audited.
