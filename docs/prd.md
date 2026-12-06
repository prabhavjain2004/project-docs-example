# Restaurant POS: Product Requirements

IDs are `PRD_P.T.S`. Rules for IDs and status words are in `RULES_1`.

## Overview

**Problem:** guests wait to order and to pay, orders are copied by hand, and owners cannot trust the day's numbers.

**Product:** one platform where many independent restaurants run table QR ordering, kitchen tickets, service and billing.

**Core workflow:** setup, menu, table QR, guest order, confirmation, kitchen, service, bill, payment, closed table.

**Users:**

| Who | Summary |
|---|---|
| Platform operator | Runs the platform. Not a restaurant user |
| Admin | Full control of one organisation |
| Staff | Limited by a permission set and outlets |
| Guest | Browses freely, orders after scanning a table |

**Not in this release:** online payments, inventory, loyalty, delivery marketplaces, native apps, printer integration.

## Phases

| Phase | Delivers |
|---|---|
| 0 | Foundation |
| 1 | Identity, tenancy and access |
| 2 | Restaurant setup |
| 3 | Menu and pricing |
| 4 | Guest ordering |
| 5 | Kitchen and service |
| 6 | Billing and payments |

---

# Phase 0: Foundation

## PRD_0.1 Principles
- **PRD_0.1.1** [Decided] Build the complete order-to-payment workflow before extra modules.
- **PRD_0.1.2** [Decided] Every feature meets the definition of done (`RULES_6`).

## PRD_0.2 Environments and release
- **PRD_0.2.1** [Decided] Development and production are separate, with separate data and secrets.
- **PRD_0.2.2** [Decided] A release is blocked when any required check fails.

---

# Phase 1: Identity, tenancy and access

## PRD_1.1 Staff sign-in
- **PRD_1.1.1** [Decided] Staff sign in with email and password. Email is verified before use.
- **PRD_1.1.2** [Decided] Sessions can be revoked. Deactivated staff lose access on their next request.

## PRD_1.2 Organisations and outlets
- **PRD_1.2.1** [Decided] An organisation has one or more outlets. With one outlet, the interface hides the outlet layer.
- **PRD_1.2.2** [Decided] A person may belong to several organisations.

## PRD_1.3 Tenant isolation
- **PRD_1.3.1** [Decided] No restaurant can read, change or infer another's private data. This covers pages, endpoints, exports, jobs, files and live updates.

Acceptance: using restaurant B's sign-in against restaurant A's identifiers returns not found.

## PRD_1.4 Access model
- **PRD_1.4.1** [Decided] No fixed job roles. Admins build permission sets from a fixed catalog.
- **PRD_1.4.2** [Decided] A staff assignment is a person, a permission set and the outlets it applies to.
- **PRD_1.4.3** [Decided] Nobody can raise their own access. The last Admin cannot be removed.
- **PRD_1.4.4** [Decided] Permission changes apply on the next request.

---

# Phase 2: Restaurant setup

## PRD_2.1 Onboarding
- **PRD_2.1.1** [Decided] A new owner can set up without help: name, outlet, tables, menu, tax choice.

## PRD_2.2 Outlet settings
- **PRD_2.2.1** [Decided] "Staff confirm orders" is a switch per outlet, on by default.
- **PRD_2.2.2** [Decided] Each outlet sets opening hours, timezone, business day cut-off and whether prices include tax.

## PRD_2.4 Tables and QR codes
- **PRD_2.4.1** [Decided] Each table has a QR code that can be printed, revoked and replaced.

---

# Phase 3: Menu and pricing

## PRD_3.1 Menu
- **PRD_3.1.1** [Decided] Categories, items, variants and add-on groups with minimum and maximum choices.
- **PRD_3.1.2** [Decided] Each item is routed to a station.

## PRD_3.2 Availability
- **PRD_3.2.1** [Decided] Outlets can override price and availability.
- **PRD_3.2.2** [Decided] Marking an item sold out reaches guests without a page reload.

## PRD_3.6 Pricing
- **PRD_3.6.1** [Decided] The server checks price and availability. Totals sent by a phone are never trusted.
- **PRD_3.6.2** [Decided] An order keeps the names, prices and tax in force when it was placed.

---

# Phase 4: Guest ordering

## PRD_4.4 QR entry
- **PRD_4.4.1** [Decided] Invalid, revoked and unknown codes show the same neutral page.

## PRD_4.5 Guest identity
- **PRD_4.5.1** [Decided] Browsing needs nothing. Ordering needs a name and phone number, stored as unverified.
- **PRD_4.5.2** [Future scope] Phone verification by one-time code.
- **PRD_4.5.3** [Decided] Guests at the same table see each other's names, never phone numbers.

## PRD_4.6 Table sessions
- **PRD_4.6.1** [Decided] The first order opens a session. Scanning alone creates nothing.
- **PRD_4.6.2** [Decided] Anyone scanning the same table joins it. All orders go on one bill.
- **PRD_4.6.3** [Decided] A table can have only one open session.
- **PRD_4.6.4** [Decided] States are `open`, `bill_requested`, `closed`. A requested bill blocks new orders.
- **PRD_4.6.5** [Decided] Sessions are never closed automatically for being old. A closed session is view-only.

Acceptance: two phones placing a first order at the same moment produce one session and two orders.

## PRD_4.7 Placing an order
- **PRD_4.7.1** [Decided] Orders are all or nothing.
- **PRD_4.7.2** [Decided] Retrying a submission never creates a duplicate.

## PRD_4.8 Tracking
- **PRD_4.8.1** [Decided] Guests see their table's orders as waiting, confirmed, in the kitchen, ready or served.

---

# Phase 5: Kitchen and service

## PRD_5.1 Order lifecycle
- **PRD_5.1.1** [Decided] `pending_confirmation`, `confirmed`, `in_preparation`, `ready`, `served`, `settled`, plus `rejected` and `cancelled`. Only listed moves are allowed.
- **PRD_5.1.2** [Decided] An order waiting too long for confirmation alerts a manager.

## PRD_5.3 Tickets
- **PRD_5.3.1** [Decided] Confirming an order creates one ticket per station.
- **PRD_5.3.2** [Decided] An order is ready only when all its tickets are ready.

## PRD_5.5 Live updates
- **PRD_5.5.1** [Decided] Screens update live, and catch up correctly after losing connection.

## PRD_5.7 Cancellation
- **PRD_5.7.1** [Proposed] Staff can cancel until preparation starts. After that it needs a void permission and a reason.

---

# Phase 6: Billing and payments

## PRD_6.1 Calculation
- **PRD_6.1.1** [Decided] Calculations are exact and repeatable.
- **PRD_6.1.2** [Open] Tax and rounding rules need review by an accountant for each launch country.

## PRD_6.2 Bills
- **PRD_6.2.1** [Decided] One bill per table session, splittable by item, person or amount.
- **PRD_6.2.2** [Proposed] The bill freezes at the first payment.

## PRD_6.4 Payments
- **PRD_6.4.1** [Decided] Staff record cash and other manual payments.
- **PRD_6.4.2** [Decided] No double recording and no paying more than is due.

## PRD_6.5 Closing
- **PRD_6.5.1** [Decided] A session closes when fully paid, or when authorised staff close it with a reason.

## PRD_6.7 Corrections
- **PRD_6.7.1** [Decided] Mistakes after closing are fixed with refunds or adjustments. The original is never edited.
