# HLD Phase 4: Guest ordering

## HLD_4.4 QR entry
- **HLD_4.4.1** [Decided] A scan proves only that someone has the code. *Because* a code can be photographed. Staff confirmation covers the gap.

## HLD_4.5 Guest identity
- **HLD_4.5.1** [Decided] No guest accounts. A name and an unverified phone number. *Because* sign-up at the table loses orders.
- **HLD_4.5.2** [Decided] An unverified phone is never used to merge guests across visits. *Because* anyone can type anyone's number.

## HLD_4.6 Table sessions
- **HLD_4.6.1** [Decided] The session starts with the first order, not the scan. *Because* browsing would otherwise mark empty tables as occupied.
- **HLD_4.6.2** [Decided] The database enforces one open session per table. *Because* two phones can submit at the same moment, and application checks alone race.
- **HLD_4.6.3** [Decided] Requesting the bill blocks ordering, and staff can unlock it. *Because* a bill that changes while being paid causes disputes.

## HLD_4.7 Placing an order
- **HLD_4.7.1** [Decided] Order, lines, history and events are written in one transaction. *Because* half an order is worse than none.
- **HLD_4.7.2** [Decided] Each submission carries an idempotency key. *Because* restaurant Wi-Fi makes guests tap twice.

## HLD_4.8 Tracking
- **HLD_4.8.1** [Decided] Guests see simple status words. *Because* internal states mean nothing to them.
