# Tech Phase 2: Restaurant setup

## Tech_2.1 Onboarding
- **Tech_2.1.1** Wizard progress is derived from real data, not a stored step number.

## Tech_2.2 Outlet settings
- **Tech_2.2.1** `branch_settings`: confirm_orders, timezone, business_day_cutoff, prices_include_tax, opening hours.

## Tech_2.4 Tables and QR
- **Tech_2.4.1** `tables`, and `qr_credentials` with a hashed 128-bit token and `revoked_at`. The QR links to `/t/{token}`.
