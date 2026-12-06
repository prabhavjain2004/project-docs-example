# Tech Phase 1: Identity, tenancy and access

## Tech_1.1 Staff sign-in
- **Tech_1.1.1** Server-side sessions in an `httpOnly` cookie, stored hashed and revocable.

## Tech_1.2 Tables
- **Tech_1.2.1** `organizations`, `branches`, `users`, `memberships`. Tenant tables carry `organization_id`.

## Tech_1.3 Isolation
- **Tech_1.3.1** `requireTenantContext()` builds the context from the session and membership.
- **Tech_1.3.2** `db.forTenant(ctx, fn)` opens a transaction and sets the organisation for row-level security. The runtime database role cannot bypass it.
- **Tech_1.3.3** A test registry lists every action and endpoint, tries tenant B against tenant A, and fails if an entry is missing.

## Tech_1.4 Permissions
- **Tech_1.4.1** The catalog is a constant in code, for example `orders.confirm`, `payments.record`, `refunds.issue`.
- **Tech_1.4.2** Tables: `permission_sets`, `permission_set_items`, `staff_assignments`.
- **Tech_1.4.3** `requirePermission(ctx, key, branchId)` runs in every service function.
