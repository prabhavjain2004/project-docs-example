# HLD Phase 3: Menu and pricing

## HLD_3.1 Menu model
- **HLD_3.1.1** [Decided] One menu per organisation, with outlet differences layered on top. *Because* chains should not maintain copies.
- **HLD_3.1.2** [Decided] Every item has at least one variant, and the price lives there. *Because* one pricing path is easier to test.

## HLD_3.2 Availability
- **HLD_3.2.1** [Decided] Sold out takes effect at once, and is checked again when an order arrives. *Because* a phone may show an old menu.

## HLD_3.6 Pricing
- **HLD_3.6.1** [Decided] One pricing function, run on the server for the real total. *Because* two implementations will disagree.
- **HLD_3.6.2** [Decided] Order lines store a snapshot. *Because* tomorrow's price change must not rewrite today's bill.
