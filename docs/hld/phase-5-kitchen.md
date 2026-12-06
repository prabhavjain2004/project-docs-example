# HLD Phase 5: Kitchen and service

## HLD_5.1 Order lifecycle
- **HLD_5.1.1** [Decided] Moves between states are an explicit list. *Because* "served, then back to pending" should be impossible.

## HLD_5.3 Tickets
- **HLD_5.3.1** [Decided] One ticket per station per order. *Because* grill and bar work at different speeds.
- **HLD_5.3.2** [Decided] Creating tickets is safe to repeat. *Because* events can be delivered twice.

## HLD_5.5 Live updates
- **HLD_5.5.1** [Decided] Live messages are only signals. Screens reload from the database. *Because* messages get lost.

## HLD_5.7 Cancellation
- **HLD_5.7.1** [Proposed] The cut-off is the start of preparation. *Because* after that, food is wasted.
