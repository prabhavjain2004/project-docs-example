# Progress

The work list. It says what to build and where to read the details.

## Rules

1. Read every ID on the `Refs` line before starting a task.
2. Work in order unless told otherwise.
3. A task is done only when its "Done when" is verified and `RULES_6` is met.
4. If blocked, say why and point to a question in [braindump.md](braindump.md).

Marks: `[ ]` Not Started, `[~]` In Progress, `[!]` Blocked, `[x]` Done.

## Overview

| Phase | Title | Status | Exit gate |
|---|---|---|---|
| 0 | Foundation | Not Started | Checks run on every change |
| 1 | Identity, tenancy and access | Not Started | Two test restaurants cannot reach each other |
| 2 | Restaurant setup | Not Started | A new owner gets tables and QR codes |
| 3 | Menu and pricing | Not Started | A full menu prices correctly |
| 4 | Guest ordering | Not Started | Two phones share one table order |
| 5 | Kitchen and service | Not Started | Scan to served works end to end |
| 6 | Billing and payments | Not Started | A simulated day reconciles to zero |

---

## Phase 0: Foundation

### 0.1 Repository and checks
Refs: `PRD_0.1`, `HLD_0.1`, `Tech_0.1`
Done when: a failing check blocks a merge.

- [ ] 0.1.1 Set up the app and module layout
- [ ] 0.1.2 Add lint, type, test and migration checks

### 0.2 Environments
Refs: `PRD_0.2`, `HLD_0.2`, `Tech_0.2`
Done when: development cannot reach production data.

- [ ] 0.2.1 Separate databases and secrets
- [ ] 0.2.2 Add .env.example

---

## Phase 1: Identity, tenancy and access

### 1.1 Staff sign-in
Refs: `PRD_1.1`, `HLD_1.1`, `Tech_1.1`
Done when: a deactivated user is refused on the next request.

- [ ] 1.1.1 Sign up, verify and sign in
- [ ] 1.1.2 Revoke sessions

### 1.2 Organisations and outlets
Refs: `PRD_1.2`, `HLD_1.2`, `Tech_1.2`
Done when: a second outlet needs no data migration.

- [ ] 1.2.1 Create tables and migrations
- [ ] 1.2.2 Switch between organisations

### 1.3 Tenant isolation
Refs: `PRD_1.3`, `HLD_1.3`, `Tech_1.3`
Done when: restaurant B gets not found for all of restaurant A.

- [ ] 1.3.1 Tenant context and scoped data layer
- [ ] 1.3.2 Row-level security
- [ ] 1.3.3 Isolation test registry

### 1.4 Permission sets
Refs: `PRD_1.4`, `HLD_1.4`, `Tech_1.4`, `UX_1.4`
Done when: a removed permission is refused at once.

- [ ] 1.4.1 Catalog and tables
- [ ] 1.4.2 Server checks
- [ ] 1.4.3 Permission screen

---

## Phase 2: Restaurant setup

### 2.1 Onboarding
Refs: `PRD_2.1`, `HLD_2.1`, `Tech_2.1`
Done when: a new owner finishes without help.

- [ ] 2.1.1 Build the wizard

### 2.2 Outlet settings
Refs: `PRD_2.2`, `HLD_2.2`, `Tech_2.2`
Done when: the confirmation switch is saved per outlet.

- [ ] 2.2.1 Settings table and screen

### 2.4 Tables and QR codes
Refs: `PRD_2.4`, `HLD_2.4`, `Tech_2.4`, `UX_2.4`
Done when: a revoked code stops working.

- [ ] 2.4.1 Tables and tokens
- [ ] 2.4.2 Printable cards

---

## Phase 3: Menu and pricing

### 3.1 Menu
Refs: `PRD_3.1`, `HLD_3.1`, `Tech_3.1`
Done when: a menu with variants and add-ons can be built.

- [ ] 3.1.1 Tables and editor

### 3.2 Availability
Refs: `PRD_3.2`, `HLD_3.2`, `Tech_3.2`, `UX_3.2`
Done when: sold out appears on an open phone.

- [ ] 3.2.1 Outlet overrides
- [ ] 3.2.2 Sold-out switch

### 3.6 Pricing engine
Refs: `PRD_3.6`, `HLD_3.6`, `Tech_3.6`
Done when: a tampered price never wins.

- [ ] 3.6.1 Write priceCart
- [ ] 3.6.2 Add fixed-total tests

---

## Phase 4: Guest ordering

### 4.4 QR entry
Refs: `PRD_4.4`, `HLD_4.4`, `Tech_4.4`
Done when: every bad code looks the same.

- [ ] 4.4.1 Entry route and rate limit

### 4.5 Guest identity
Refs: `PRD_4.5`, `HLD_4.5`, `Tech_4.5`
Done when: a phone number is never shown to another guest.

- [ ] 4.5.1 Participants and tokens

### 4.6 Table sessions
Refs: `PRD_4.6`, `HLD_4.6`, `Tech_4.6`, `UX_4.6`
Done when: two simultaneous first orders make one session.

- [ ] 4.6.1 Table and partial unique index
- [ ] 4.6.2 getOrCreateOpenSession with a concurrency test
- [ ] 4.6.3 Bill-requested and disabled-table rules
- [ ] 4.6.4 Long-open session alert
- [ ] 4.6.5 Guest messages

### 4.7 Placing an order
Refs: `PRD_4.7`, `HLD_4.7`, `Tech_4.7`, `UX_4.7`
Done when: submitting twice makes one order.

- [ ] 4.7.1 Cart
- [ ] 4.7.2 Order endpoint in one transaction
- [ ] 4.7.3 Idempotency and order numbers

### 4.8 Tracking
Refs: `PRD_4.8`, `HLD_4.8`, `Tech_4.8`, `UX_4.8`
Done when: a guest sees only their table.

- [ ] 4.8.1 Tracking endpoint and screen

---

## Phase 5: Kitchen and service

### 5.1 Order lifecycle
Refs: `PRD_5.1`, `HLD_5.1`, `Tech_5.1`
Done when: illegal moves are refused.

- [ ] 5.1.1 State machine
- [ ] 5.1.2 Confirmation escalation

### 5.3 Tickets
Refs: `PRD_5.3`, `HLD_5.3`, `Tech_5.3`, `UX_5.4`
Done when: a repeated event creates no extra ticket.

- [ ] 5.3.1 Routing and tickets
- [ ] 5.3.2 Kitchen board

### 5.5 Live updates
Refs: `PRD_5.5`, `HLD_5.5`, `Tech_5.5`
Done when: a reconnected screen is correct.

- [ ] 5.5.1 Outbox and authorised channels

### 5.7 Cancellation
Refs: `PRD_5.7`, `HLD_5.7`, `Tech_5.7`
Done when: late cancellation needs the void permission.

- [ ] 5.7.1 Cancellation rules

---

## Phase 6: Billing and payments

### 6.1 Money and tax
Refs: `PRD_6.1`, `HLD_6.1`, `Tech_6.1`
Done when: totals match reviewed examples.

- [ ] 6.1.1 Money helpers
- [ ] 6.1.2 Tax rules (needs Q2)

### 6.2 Bills
Refs: `PRD_6.2`, `HLD_6.2`, `Tech_6.2`, `UX_6.2`
Done when: split parts add up to the total.

- [ ] 6.2.1 Build and split bills

### 6.4 Payments
Refs: `PRD_6.4`, `HLD_6.4`, `Tech_6.4`
Done when: a double tap records one payment.

- [ ] 6.4.1 Record manual payments

### 6.5 Closing
Refs: `PRD_6.5`, `HLD_6.5`, `Tech_6.5`
Done when: a pending order blocks closing as paid.

- [ ] 6.5.1 Close rules

### 6.7 Corrections
Refs: `PRD_6.7`, `HLD_6.7`, `Tech_6.7`
Done when: the original bill never changes.

- [ ] 6.7.1 Refunds and adjustments
