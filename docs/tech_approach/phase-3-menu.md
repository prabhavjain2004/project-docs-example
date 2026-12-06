# Tech Phase 3: Menu and pricing

## Tech_3.1 Tables
- **Tech_3.1.1** `categories`, `items`, `variants`, `modifier_groups`, `modifiers`. Items hold a station key.

## Tech_3.2 Availability
- **Tech_3.2.1** `branch_item_overrides` for price, visibility and sold out. A change emits `menu.changed`.

## Tech_3.6 Pricing engine
- **Tech_3.6.1** `priceCart(cart, menu, settings, now)` is a pure function with no database access.
- **Tech_3.6.2** It returns priced lines and totals, or a list of issues such as "sold out".
- **Tech_3.6.3** Unit tests use fixed examples with expected totals.
