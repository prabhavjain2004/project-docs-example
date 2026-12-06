# Tech Phase 5: Kitchen and service

## Tech_5.1 State machine
- **Tech_5.1.1** A constant map of allowed moves. `transitionOrder()` locks the row, checks, writes history. Illegal moves throw.
- **Tech_5.1.2** A delayed job escalates orders still pending after the outlet's timeout.

## Tech_5.3 Tickets
- **Tech_5.3.1** `tickets` is unique on order and station. States: `queued`, `preparing`, `ready`, `cancelled`.
- **Tech_5.3.2** After a ticket update, in the same transaction, the order becomes ready only if every live ticket is ready.

## Tech_5.5 Live updates
- **Tech_5.5.1** Events are written to an outbox table in the same transaction, then published.
- **Tech_5.5.2** Channels are authorised per outlet or session. On reconnect, clients refetch.

## Tech_5.7 Cancellation
- **Tech_5.7.1** The transition checks `orders.cancel` before preparation and `voids.issue` after.
