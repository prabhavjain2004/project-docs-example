# HLD Phase 1: Identity, tenancy and access

## HLD_1.1 Identity
- **HLD_1.1.1** [Decided] Staff and guests are separate realms with separate cookies. *Because* a guest credential must never open a staff screen.

## HLD_1.2 Tenancy
- **HLD_1.2.1** [Decided] Organisation, then outlets, with at least one outlet always. *Because* adding a second location then needs no data migration.

## HLD_1.3 Isolation
- **HLD_1.3.1** [Decided] Two layers: scoped queries in code and row-level security in the database. *Because* one forgotten filter must not leak a restaurant's data.
- **HLD_1.3.2** [Decided] Missing refusal tests fail the build. *Because* isolation that is not tested decays.

## HLD_1.4 Access
- **HLD_1.4.1** [Decided] Permission sets instead of fixed roles. *Because* a "cashier" differs between restaurants.
- **HLD_1.4.2** [Decided] Permissions are read on each request, not stored in the session. *Because* removing refund rights must work immediately.
