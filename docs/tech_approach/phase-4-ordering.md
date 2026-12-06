# Tech Phase 4: Guest ordering

## Tech_4.4 QR entry
- **Tech_4.4.1** `/t/[token]` hashes the token and checks table, outlet and opening hours. All invalid cases return the same page. Rate limited.
- **Tech_4.4.2** Success sets a short-lived signed table cookie.

## Tech_4.5 Guest identity
- **Tech_4.5.1** `session_participants`: session, display name, encrypted phone, `phone_verified = false`, hashed device token.
- **Tech_4.5.2** The participant token works for one session and expires when it closes.

## Tech_4.6 Table sessions
- **Tech_4.6.1** `table_sessions`: organisation, branch, table, status, close_reason, opened_at, closed_at.
- **Tech_4.6.2** A partial unique index on `table_id WHERE status <> 'closed'`. `getOrCreateOpenSession(tx, tableId)` inserts with `ON CONFLICT DO NOTHING`, then selects and locks the open row.
- **Tech_4.6.3** Ordering is refused with `bill_requested` or `table_disabled`.
- **Tech_4.6.4** A scheduled job alerts a manager about long-open sessions and never closes them.

```sql
CREATE UNIQUE INDEX one_open_session_per_table
  ON table_sessions (table_id)
  WHERE status <> 'closed';
```

## Tech_4.7 Placing an order
- **Tech_4.7.1** `POST /api/orders` with an idempotency key. One transaction: check table, price, get session, participant, order number, order and lines, history, event.
- **Tech_4.7.2** Unique on organisation and idempotency key. A retry returns the stored response.
- **Tech_4.7.3** `branch_counters` gives short order numbers per business day.

## Tech_4.8 Tracking
- **Tech_4.8.1** `GET /api/session/orders` returns the session's orders. It polls until `Tech_5.5` exists.
