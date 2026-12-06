# HLD Phase 0: Foundation

## HLD_0.1 Shape of the system
- **HLD_0.1.1** [Decided] A modular monolith. *Because* one small team can ship and debug one application, and module boundaries keep a later split possible.
- **HLD_0.1.2** [Decided] One relational database. *Because* orders and money need transactions.

## HLD_0.2 Environments
- **HLD_0.2.1** [Decided] Development and production share no data or secrets. *Because* a test must never touch a real bill.
