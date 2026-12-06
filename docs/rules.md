# Rules

## RULES_1 Documentation
- **RULES_1.1** IDs are stable. Never renumber or reuse one. Mark a replaced item `Superseded by <ID>`.
- **RULES_1.2** Cross-reference by ID, never "see above".
- **RULES_1.3** Status words: `[Decided]` agreed, `[Proposed]` awaiting confirmation, `[Open]` needs a decision, `[Future scope]` do not build.
- **RULES_1.4** If code and documents disagree, say so and fix one of them in the same change.

## RULES_2 Architecture
- **RULES_2.1** One modular application. Modules are imported only through their public entry file.
- **RULES_2.2** The server decides prices, availability, permissions and totals.
- **RULES_2.3** Money is stored as integers in minor units. No floating point.
- **RULES_2.4** Fail closed. Unknown, revoked and cross-tenant identifiers behave like "not found".
- **RULES_2.5** Anything a client may retry is idempotent.

## RULES_3 Tenant safety
- **RULES_3.1** Tenant context comes from the signed-in identity, never from an id sent by the client.
- **RULES_3.2** Every new endpoint or service function is added to the isolation test registry (`Tech_1.3.3`).

## RULES_4 Database
- **RULES_4.1** Change the schema only through committed migrations.
- **RULES_4.2** Never drop or rewrite data without asking.
- **RULES_4.3** Financial and audit records are append-only. Corrections are new rows.

## RULES_5 Security
- **RULES_5.1** Never read, print or commit secrets. Add variable names only to `.env.example`.
- **RULES_5.2** Personal data never goes into logs.

## RULES_6 Definition of done
- **RULES_6.1** Validation and authorisation on the server.
- **RULES_6.2** Tests, including a permission refusal and, where relevant, concurrency.
- **RULES_6.3** Loading, empty, error and success states on screens.
- **RULES_6.4** Documents and progress updated.
