# Transactions API

The canonical public contract is lenver-backend/openapi.yaml (`lenver-backend/blob/main/openapi.yaml`). This page keeps only shared behavior.

`POST /transactions` requires a Bearer access token and a UUID `Idempotency-Key`. Reserve each new intent at `POST /transactions/reserve` with the same key and complete body before creation. A new write without a live reservation is rejected. The request uses camelCase fields, a decimal string for `amountMinor` between 1 and 999,999,999, `expense` or `income`, and a stable `clientMutationId`. A legacy JSON integer within the same range is accepted. The response encodes cents as a decimal string. Send `occurredAt` with an explicit RFC 3339 offset and at most six fractional digits.

The reservation response contains `intent.status`. Submit the legacy write only for `reserved`; for `committed`, replay or look up the canonical receipt; for `closed_no_effect`, stop without submitting. Repeating a reservation does not extend its fixed window.

The backend derives `userId` from the JWT, verifies account and category ownership, and requires transaction currency to match the account. A successful write returns the canonical transaction response. Reusing a key with the same complete payload replays the stored response; a different payload returns `409 Conflict`. Pending equivalence uses all frozen request terms, including `clientMutationId`; matching amount or description alone does not collapse operations, and distinct mutation UUIDs may represent independent movements with otherwise equal economic fields.

Authentication failures return `401`. A missing account or category, or one that belongs to another user, returns `404`. A currency that does not match the account returns `400`.

The transaction and idempotency record are committed atomically in PostgreSQL. The request hash includes the complete logical payload. Client retry behavior and UI details remain documented in [Lenver iOS](https://github.com/lenver-hq/lenver-ios).
