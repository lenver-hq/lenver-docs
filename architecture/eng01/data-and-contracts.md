# Data and contracts

## Conceptual entity–relationship model

This is the approved target domain vocabulary, not a claim that each entity already has a physical table. Current and future storage are separated below.

```mermaid
erDiagram
    HOLDER ||--o{ ACCESS_METHOD : owns
    HOLDER ||--o| FINANCIAL_ACCOUNT : promotes
    HOLDER ||--o{ PROTECTED_INTENT : authorizes
    HOLDER ||--o| DELETION_REQUEST : accepts
    FINANCIAL_ACCOUNT ||--|{ OPENING_BASE_VERSION : declares
    FINANCIAL_ACCOUNT ||--o{ MOVEMENT : records
    FINANCIAL_ACCOUNT ||--o{ BALANCE_CHECK : observes
    MOVEMENT ||--o{ MOVEMENT_VERSION : revises
    BALANCE_CHECK ||--o{ ATTRIBUTION : considers
    MOVEMENT ||--o{ ATTRIBUTION : contributes
    BALANCE_CHECK ||--o| BALANCE_CHECK : succeeds
    ATTRIBUTION ||--o{ ATTRIBUTION_EVENT : documents
    PROTECTED_INTENT ||--o| RECEIPT : resolves
```

Holder identity, financial account and access method have independent lifecycles. A check is an observation; it never creates a money movement. A movement can support different eligible check pairs after distinct decisions. One pair can have independent attribution events. Legacy financial accounts may exist outside the one promoted account. Deletion erases personal records under its lifecycle policy, including ordinary audit records where applicable.

## Implemented entity–relationship model (`lenver-backend/db.sql`)

This diagram records the physical model present at V0, not the current checkpoint schema. V6-A adds coordinated-deletion request/status tables in its local migration. V6-B2.1 adds a local laboratory adapter for independently stored recovery evidence; V6-B2.2 connects that adapter to live PostgreSQL provenance reads and adds a cross-process local append lock plus reconciliation-manifest validation. V6-B2.4 adds J/K evidence for versioned movements; V6-B2.5 adds the same evidence pattern for balance checks; V6-B2.6 covers account/base opening and legacy account/movement writers without inventing revisions for those operations. V6-B2.7 serializes verification, writer decisions and append across local processes. It aligns the four instrumented keyed operations with the holder-wide receipt key namespace and rejects equivalent pending terms before another intent is appended. V6-B2.11 records 16 locally integrated writers, including contextual authorization issuance and intent close/acknowledgement. Audit authorization issuance reserves the original protected audit intent; retry returns the same proof identifier, the protected audit consumes it once, and the audit receipt prevents reissuance after consumption. Closing a reserved intent adds `INTENT_CLOSED_NO_EFFECT`; acknowledgement has its own idempotent J/K terminal. V6-B2.12 adds PostgreSQL-proved J/K coverage for logout and password-change confirmation through the existing holder transaction. Coverage is now 18/39; all-writer admission remains closed. See the B2.7 incremental report (local evidence reference), B2.10 incremental report (local evidence reference), B2.11 incremental report (local evidence reference), and B2.12 incremental report (local evidence reference). These local changes remain outside `db.sql` and do not establish provider-independent storage, credentials or key custody. `lenver_schema_version` is a single compatibility marker, not a migration ledger.

```mermaid
erDiagram
    USERS ||--o{ ACCOUNTS : owns
    USERS ||--o{ CATEGORIES : owns
    USERS ||--o{ TRANSACTIONS : owns
    USERS ||--o{ IDEMPOTENCY_KEYS : scopes
    USERS ||--o{ AUTH_IDENTITIES : has
    USERS ||--o{ REFRESH_SESSIONS : has
    AUTH_IDENTITIES o|--o{ REFRESH_SESSIONS : refreshes
    ACCOUNTS ||--o{ TRANSACTIONS : contains
    CATEGORIES o|--o{ TRANSACTIONS : labels
    ACCOUNTS ||--o| MVP_ACCOUNTS : promoted_account
    MVP_ACCOUNTS ||--o{ MVP_BALANCE_CHECKS : observes
    MVP_ACCOUNTS ||--o{ MVP_EXPENSE_RECOVERIES : records
    MVP_ACCOUNTS ||--o{ MVP_MOVEMENT_VERSIONS : audits
    MVP_ACCOUNTS ||--o{ MVP_BASE_VERSIONS : versions
    TRANSACTIONS ||--o{ MVP_EXPENSE_RECOVERIES : recovers
    TRANSACTIONS ||--o{ MVP_MOVEMENT_VERSIONS : revises
    MVP_BALANCE_CHECKS ||--o{ MVP_EXPENSE_RECOVERIES : explains
    MVP_BALANCE_CHECKS ||--o| MVP_CHECK_REPLACEMENTS : original_check
    MVP_CHECK_REPLACEMENTS }o--|| MVP_BALANCE_CHECKS : replacement_check
    IDEMPOTENCY_KEYS ||--o{ MVP_BALANCE_CHECKS : receipt
    IDEMPOTENCY_KEYS ||--o{ MVP_EXPENSE_RECOVERIES : receipt
    IDEMPOTENCY_KEYS ||--o{ MVP_MOVEMENT_VERSIONS : receipt
    IDEMPOTENCY_KEYS o|--o{ MVP_BASE_VERSIONS : receipt
```

| Relation / invariant | Current schema enforcement |
| --- | --- |
| User to account/category/transaction | `user_id` FKs plus composite `(user_id, id)` and `(user_id, account_id, currency)` references prevent cross-owner or wrong-currency links. |
| User to promoted account | `mvp_accounts.user_id` is primary key; its composite FK binds the chosen account and BRL currency. A separate unique account constraint prevents promoting an account twice. |
| Apple identity and refresh session | Provider/subject and user/provider are unique. Refresh sessions bind the optional identity to the same user; identity reparenting is blocked. Deferred triggers require each user to retain a password or external identity. |
| Movement, check, recovery and audit | Composite owner/account FKs bind facts and versions to one promoted account. Checks and versions use revision uniqueness; recoveries uniquely bind check/movement and optional external reference. Replacement predecessor and successor IDs are unique and point to checks of the same user/account. |
| Idempotency | `(user_id, idempotency_key)` is unique. MVP movements, checks, recoveries and base changes link to that receipt key using deferred FKs; the existing table stores canonical response JSON. Current schema does not provide a separate unresolved-intent state machine. |
| Compatibility marker | `lenver_schema_version` enforces one singleton row and a bounded version string. The clean bootstrap and V0 migration set it to `20261126_v0`; it does not record migration hashes, execution identity or per-migration history. |

Source-to-schema verification is reproducible with `npm run verify:compatibility` in the backend. The upgrade fixture is pinned to pre-I1 commit `3d9460708100339774eba811e8c7f21510211cb8`; it is a synthetic database fixture, not proof about any deployed database.

## Target logical entity–relationship model (partially implemented in V6-A)

The target adds protected intents/receipts, deletion status and separately durable recovery evidence. Coordinated-deletion request/status is implemented in the V6-A local checkpoint; other target elements remain design-only unless listed as implemented elsewhere in this document. This diagram groups intended joins. The constraint table defines desired ownership, lifecycle exceptions and self-references.

```mermaid
erDiagram
    USERS ||--o{ AUTH_IDENTITIES : owns
    USERS ||--o{ SESSIONS : owns
    USERS ||--o{ ACCOUNTS : owns
    USERS ||--o{ INTENT_RECORDS : scopes
    USERS o|--o| DELETION_STATUS : initiated
    ACCOUNTS ||--o| MVP_ACCOUNTS : extends
    ACCOUNTS ||--o{ TRANSACTIONS : contains
    MVP_ACCOUNTS ||--|{ BASE_VERSIONS : records
    MVP_ACCOUNTS ||--o{ BALANCE_CHECKS : observes
    TRANSACTIONS ||--o{ MOVEMENT_VERSIONS : revises
    TRANSACTIONS ||--o{ ATTRIBUTIONS : links
    BALANCE_CHECKS ||--o{ ATTRIBUTIONS : links
    BALANCE_CHECKS ||--o{ CHECK_REPLACEMENTS : participates
    ATTRIBUTIONS ||--o{ ATTRIBUTION_EVENTS : records
    INTENT_RECORDS ||--o| RECEIPTS : resolves
    USERS {
      uuid holder_id PK
      string lifecycle
    }
    ACCOUNTS {
      uuid account_id PK
      uuid holder_id FK
    }
    MVP_ACCOUNTS {
      uuid account_id PK,FK
      uuid holder_id UK,FK
      bigint revision
      string account_zone
    }
    TRANSACTIONS {
      uuid movement_id PK
      uuid account_id FK
      bigint amount_minor
    }
    BALANCE_CHECKS {
      uuid check_id PK
      uuid account_id FK
      timestamptz cutoff
      timestamptz recorded_at
    }
    INTENT_RECORDS {
      uuid holder_id PK,FK
      uuid operation_key PK
      string scope
      string state
    }
    RECEIPTS {
      uuid holder_id PK,FK
      uuid operation_key PK,FK
      jsonb canonical_response
    }
    DELETION_STATUS {
      uuid request_id PK
      string proof_digest
      string state
    }
```

| Rule | Enforce and verify |
| --- | --- |
| Ownership and access | Primary IDs remain stable. Composite unique keys and FKs on ownership tuples protect cross-account references. All queries scope by authenticated holder and target. Unique external provider/subject; no email merge. At most one promoted MVP account per holder. The holder can have zero before confirmed opening or adoption. Cleanup removes the holder link from final minimal status. Keep legacy category references and values. |
| Money | BRL throughout C+A. Movement amount positive 1–999,999,999 cents; type supplies sign. Base and stated amount are signed Int64, including explicit zero. Use PostgreSQL bigint for source cents, numeric integer for derived sums and differences. Sum/cast before subtraction and never convert to JS Number or truncate through Swift Int64 when decoding derived values. |
| Wire and client precision | Signed canonical base-10 integer strings for amounts, aggregates and revisions, with schema bounds and consumer validation per field. Parse base/informed into Swift Int64 with explicit errors. Keep wide server aggregates as canonical strings and format with integer string grouping/separation; no unbounded arithmetic on iOS and no floating fallback. Legacy number fields keep their prior contract. Unavailable values carry status with no amount. |
| Coverage and time | Store named account zone and original precision. An exact occurrence is an instant plus input offset where civil-time ambiguity applies. A civil day is the interval from its local start to next local start, end exclusive. Never add 24h to get the next local day. T0 and a check cutoff are inclusive for exact instants. A day-only occurrence is admitted only when every instant in that interval has the same membership at each relevant boundary and future-time guard. If the last eligible boundary touches the excluded end, classify by the half-open rule; an exact fact at the cutoff still belongs. Reject nonexistent time and require the offset for repeated local hour. Preserve original date and range when refining; track timezone database fixture/version. |
| Revision and snapshot | Serialize single-account commands; bind one authoritative revision and explicit query lineage to values. Select eligible effective versions under that revision. Balance = signed base + income − expense in covered window. Difference = calculated − declared. Distinguish current balance, frozen original, recalculated cut and residual. Use one transaction snapshot for multiple read statements or one consistent SQL statement. Suspended/absent base produces a distinct unavailable state; retain historical originals and suppress dependent writes. |
| Corrections | Immutable originals; append actor, target, source revision, server-assigned recordedAt from the committed row, reason, evidence class and effect. Real recovery inserts movement and link together. Unique account/source/reference where genuine reference exists, pair identity unique, active/effective relation revisioned. Withdrawal/restore changes attribution only, requires its own confirmed request and evidence for restoration. A replay returns the original receipt. Attributed re-opening requires proof of the prior attributed-zero episode. Zero coincidence and reversed residual are distinct. |
| Succession and most recent | Check replacement edges are same-account, one outgoing/incoming maximum and strictly increasing creation revision to prevent cycles; no inherited attribution. Preserve both edge reasons for A→B→C. IF-13 selects active checks by cutoff DESC, server recorded instant DESC, canonical stable ID ASC with deterministic ordering; selected unavailable recalculation stays selected. Empty confirmed result is separate from unavailable or unauthorized. |
| Atomicity | One database transaction commits effect, account revision, evidence/trail and canonical scoped receipt. Failed validation/timeout before commit leaves no financial effect. Externally stable receipt records a successful commit even if iOS reread fails. Transaction-level serialization is paired with constraints. |
| Exclusion | Authorize/recheck commit under stable holder guard before intent/receipt and account locks. Hold the same guard in identity/session transitions that alter write authority, account creation/adoption, every legacy/runtime writer and deletion acceptance. Acquire dependent locks in stable order, migrate the whole writer set before relying on the fence. Provider I/O outside database transactions. |

Attribution tests exercise nonzero original, exact proof contribution, partial same sign, unrelated zero, inverse sign and re-opening after each kind of zero. Independent check observations can share a cutoff without implying duplication. Money test cases include signed endpoints, explicit zero, one unit beyond limits, aggregate beyond Int64 and exact rendering in both locales. See RF-016–047, IF-10/12/13, RNF-01–07/16/17 and MF01.1 invariants. [PostgreSQL 16 locking](https://www.postgresql.org/docs/16/explicit-locking.html) · [PostgreSQL 16 numeric types](https://www.postgresql.org/docs/16/datatype-numeric.html).

## Target interfaces and versioning

Relative path names below are candidates for backend OpenAPI. The API owns schema and validation, iOS uses Foundation Codable and stable localized error mapping, and SQL constraints protect persisted state. Shape decisions are versioned independently of app marketing version and schema migration checksums. All successful finance reads identify the scope and revision. All commands get an application idempotency key for the logical intent, a frozen canonical payload and its type/target; preview confirmation includes expected revision, bound preview token, explicit confirmation and reason/reauth when required. Inputs are strictly validated. Errors carry stable code and opaque diagnostic correlation ID, with no financial or credential data in operational logs.

| Family | Established I1–I5 | Proposed official versioned boundary |
| --- | --- | --- |
| Identity | `/auth/register`, login, Apple/link, refresh, logout | `/v1/auth/…` plus verify/resend, recovery, authorized unlink, contextual proof and session lifecycle. Competing claims are exclusive in DB. Verified method and lifecycle determine financial authority. |
| Account / adoption | `GET/POST /mvp/account`, previews, legacy blocked | `/v1/account`, opening and adoption previews/commands. Return explicit missing, legacy blocked, active or suspended state. Opening or eligible adoption applies explicit base, T0 and zone without inventing facts. |
| Movements and history | `/mvp/transactions` and history cursor | `/v1/account/movements` with full authorized description search, exclusive type, civil-day period and cursor bound to scope, version, filters and ordering. Return page + cursor + revision. Cursor mismatch restarts authorized query. ID-addressable detail and original/versions. |
| Checks | Preview, write and listing | `/v1/account/checks` and previews, distinct original/current/residual and explicit IF-13 reference. Return separate predecessor/successor identities and reasons. |
| Recovery / corrections | Recovery and audit preview/confirm, base/movement versions | Separate eligibility/preview and confirm endpoints for link/recover, withdraw/restore, movement correction/invalidation, succession, base suspend/correct and temporal refinement. Preserve tested DTOs internally. No persistent financial effect on preview. |
| Protected resumption | Replay through original POST | Candidate `GET /v1/intents/{id}` for pure authorized status, original POST for explicit replay. Scope-bound registration and terminal no-effect semantics below. Read protects receipt and does not consume or renew authority. |
| Deletion | Local V6-A OpenAPI exposes reauthentication, request creation and status lookup routes. | Scoped reauth, stable request ID and protected proof precede sending; `202` follows the holder barrier and durable deletion job. Status lookup is restricted and does not expose finance data. Local synthetic validation only; not deployed. |

## V0 writer, role, version and migration inventory

### Current write-capable surface

| Writer / entry point | Persisted scope | Compatibility and control observed |
| --- | --- | --- |
| iOS clients | Call API only; no direct database connection. | App marketing/build version is `1.0`/`1`; production Release is unchanged. The shared `Lenver Staging` scheme archives `StagingRelease` with fixed bundle ID `com.ferrari.lenver.staging`, the allowlisted staging host and endpoint-scoped Keychain. It composes the existing C+A `MvpAccountService`; the legacy transaction service remains production-only. No production role or provider credential is embedded. Server-side identity/data isolation remains unverified. |
| Auth controller: `POST /auth/register`, `/login`, `/apple`, `/apple/link`, `/refresh`, `/logout` | `users`, `auth_identities`, `refresh_sessions`. | Existing-holder identity commands use `holderTransaction`; registration creates a new `users` row and therefore has no prior holder lock. The checkpoint fence covers child-row writes by the restricted roles. Email verification/recovery/unlink APIs remain outside the current OpenAPI; deletion routes are listed above. |
| Legacy accounts: `POST /accounts` | `accounts` and `account_creation_receipts`. | B2.9 requires a client-generated UUID in `Idempotency-Key`. The current holder and key identify the original creation. Matching terms replay the original `201` response. Changed terms return `409`. Different keys can create accounts with identical terms. The PostgreSQL proof covers atomic persistence, concurrent replay and J/K reconciliation. |
| Legacy transactions: `POST /transactions` and `/transactions/reserve` | `transactions`, `idempotency_keys`, protected intent. | B2.7 proved concurrent reservation and replay with one movement, one canonical receipt, one committed intent and one J/K pair. The terminal carries the persisted legacy effect and receipt without a revision transition. |
| MVP movements: `POST /mvp/transactions` and `/mvp/transactions/reserve` | `transactions`, scoped idempotency receipt, protected intent and account revision. | B2.7 proved the concurrent reservation and recovery paths with one movement, receipt, committed intent and J/K pair. The recovered effect matched previous revision 1 and current revision 2. |
| MVP balance checks: `POST /mvp/checks` and `/mvp/checks/reserve` | `mvp_balance_checks`, scoped idempotency receipt, protected intent and account revision. | B2.7 proved concurrent reservation and recovery with one balance check, receipt, committed intent and J/K pair. The recovered effect matched previous revision 1 and current revision 2. |
| MVP account/base opening: `POST /mvp/account` and `/mvp/account/reserve` | Account/base rows, scoped idempotency receipt and protected intent. | B2.7 proved concurrent reservation and recovery with one account, one base, one receipt, one committed intent and one J/K pair. The response records the initial revision 1. J/K records no previous-revision transition for a new base. |
| MVP recovery writers: `POST /mvp/recoveries` and `/reserve` | Movement/recovery rows and protected receipts. | B2.10 proved the J/K effect and receipt pair in PostgreSQL. Expense recovery can write both a movement and a recovery row. |
| MVP contextual audit: `POST /mvp/audit-authorizations`, `POST /mvp/audited-changes` and `/reserve` | Contextual authorization, audited versions and protected receipt. | B2.11 binds issuance to the reserved audit intent and holder/session authority. Same-key retries return the same proof ID and keep one authorization row; the protected command consumes it atomically, while a committed receipt blocks reissuance. J/K confirms the audit effect only after its PostgreSQL commit. This is local proof; restore and deployed validation remain open. |
| Protected intent lifecycle: `POST /mvp/intents/close` and `/mvp/intents/acknowledge` | `mvp_write_intents` and related receipts. | B2.11 appends `INTENT_CLOSED_NO_EFFECT` only after PostgreSQL commits a definitive no-effect close. Acknowledgement has a separate idempotent J/K intent/effect pair; a lost confirmation is recovered by replay without changing the acknowledgement timestamp. PostgreSQL rejects late writes after close. |
| Identity/session writers: `POST /auth/logout` and `POST /auth/password/change` | `refresh_sessions`, `identity_password_changes`, and password/session authority. | B2.12 uses the existing holder transaction for both writers. Logout's `revoked_at` transition is monotonic; password change binds replay to the committed proof, operation, family, and password fingerprint. Business identifiers and payloads enter J/K only as HMAC references/digests; standard chain/provenance fields remain. Each route has focused disposable-PostgreSQL proof; other identity/session writers remain uncovered. |
| MVP previews | Account, check, recovery and audit preview endpoints are POST requests. | Preview verbs do not imply a financial effect; the endpoints read state and do not belong to the J/K financial-writer set. |
| Authorized direct SQL/job writers | Direct writes to application-owned financial state. | Included in the required V6 writer inventory, but owners, callers, transaction boundaries and J/K evidence remain unproved. |
| Migration operator | Direct SQL against the selected database. | Ordered migrations exist, but no application migration runner or durable migration ledger is present. The checkpoint migration is applied explicitly by the local fixture; actual deployment ownership, role mapping and migration execution remain unverified. |

The runtime reads `DATABASE_URL`, `IDENTITY_DATABASE_URL` and `PROOF_ISSUER_DATABASE_URL`; source configuration does not establish which login is assigned each role in an external environment. ER03-P04 defines local database roles and grants in migration SQL. External role membership, login privileges, TLS, hosting and deployed schema remain unverified. The readiness query requires runtime-role `SELECT` on `lenver_schema_version`; retain that deployment prerequisite.

#### B2.9 compatibility of account creation

Apply `20261206_v6b_replay_account_creation.sql` after the recovery provenance migration before routing traffic to the updated API. The migration adds a holder-scoped receipt with a composite foreign key to the account. The restricted finance role can insert and read the receipt. The existing coordinated parent deletion cascades to the receipt. The holder lock, session recheck and unique key protect the account and original response in the same transaction. The J/K reference `accounts.create.v2:<key>` distinguishes keyed creations from earlier evidence that used a server-generated account ID. Historical rows require no backfill.

Upgrade each account-creation consumer to durably retain the UUID and terms before sending. Resolve uncertain unkeyed writes from before cutover before issuing a new creation. The API rejects absent or invalid headers with `400 IDEMPOTENCY_KEY_REQUIRED`. Keep old writer binaries out of the serving pool during cutover. The additive migration retains the V6-A compatibility marker, so the deployment sequence must verify the new relation explicitly. The account response and `GET /accounts` shape stay compatible. Account creation introduces no new operation value in `GET /mvp/intents/pending`. The checkpoint iOS client uses the MVP account path. The verified callers of the legacy route in the checkpoint are backend and S06 fixtures.

### V5 checkpoint · local role, privilege and holder-barrier inventory · 5 December 2026

The local candidate defines distinct `lenver_finance`, `lenver_identity`, `lenver_proof_issuer` and `lenver_protected_effect` roles in `20261202_er03_p04.sql`. Runtime login configuration and any non-application SQL writers are not established by this repository inventory.

| Role / writer | Direct local privileges | Holder-barrier path in the candidate |
| --- | --- | --- |
| `lenver_finance` | SELECT on finance read models and categories; SELECT/INSERT on accounts, transactions, idempotency and MVP write tables; column UPDATE on `accounts.name`, `idempotency_keys.created_at` and `mvp_accounts.revision`; no direct DELETE on these tables. | App finance services call `authorizeFinancialWrite` before DML. The checkpoint adds enabled BEFORE ROW triggers for INSERT/UPDATE/DELETE on every granted holder-owned table; `transactions` retains an INSERT-only trigger before its promotion fence. Direct protected intents/effects/receipts use security-definer functions that acquire the holder. |
| `lenver_identity` | SELECT/INSERT on users, auth identities, refresh sessions and identity method receipts; UPDATE only on listed identity/session columns; SELECT/INSERT/UPDATE/DELETE on email proofs and password changes as granted; no direct financial writes. | Existing-holder app commands use `holderTransaction`. Checkpoint triggers cover the granted child-table INSERT/UPDATE/DELETE paths. `users` is the holder row itself, so its UPDATE locks that row; registering a new user creates a new holder and is not a same-holder write. |
| `lenver_proof_issuer` | Selected-column reads on identity/session evidence; INSERT on the specified contextual authorization columns; no direct UPDATE/DELETE of contextual authorizations or financial effect. | Proof issuance runs through holder-locked contextual work. The checkpoint's INSERT trigger adds a database guard to its granted proof write. |
| `lenver_protected_effect` | NOLOGIN role; narrowly granted tables and security-definer routines for protected finance effects, receipt anchors and proof consumption. Not a runtime login or member of runtime roles. | Each protected entry point locks the holder before its row changes; contextual commands also require READ COMMITTED. The checkpoint trigger adds defense in depth on direct row mutations performed by these routines. |

The checkpoint migration places the generic guard on `accounts`, `idempotency_keys`, `mvp_accounts`, balance checks, recoveries, movement/base/attribution versions, auth identities, refresh sessions, identity method receipts, email proofs, password changes and contextual authorizations. The local test checks enabled trigger event masks against that list and exercises finance-role INSERT/UPDATE plus identity-role DELETE under a competing holder lock, including rollback. Application writers take the holder lock before child-row locks. PostgreSQL row triggers run after the target child row is locked, so a direct UPDATE/DELETE can invert that order and result in a deadlock (`40P01`); either transaction rolls back, and V6 must handle that bounded outcome through whole-transaction retry or a proven write-quiescence rule. This local proof does not cover deployed logins, jobs, scripts, operators, or every row shape; inventoried external writers remain a promotion gate.

### Version and pairing matrix

| Component | Current identifier | V0 evidence | Current compatibility boundary |
| --- | --- | --- | --- |
| iOS client | App `1.0` build `1`; bundle IDs `com.ferrari.lenver` (production) and fixed `com.ferrari.lenver.staging` (internal `StagingRelease`). | Source revision, generic build, focused environment/C+A tests and Simulator isolation tests are separate evidence. | No formal min/max API matrix. Production Release keeps its existing host and Keychain service. Staging is fixed to `fintech-api-staging.onrender.com`, uses its own bundle ID and endpoint-scoped Keychain, and fails closed for another release host. The host's deployed isolation, signing/profile, provider configuration and physical TestFlight behavior remain unverified. REN01 preserves Apple identifiers pending its separately authorized compatibility plan. |
| API | OpenAPI `info.version: 0.0.1`; current identity/legacy paths are unversioned, MVP paths use `/mvp`. | Build, HTTP tests and OpenAPI file hash. `/ready` is additive. | No `/v1` namespace or declared old-client support window exists yet. Do not silently redefine existing route semantics. |
| PostgreSQL schema | Compatibility marker `20261126_v0`; PostgreSQL major 16. | Clean `db.sql` bootstrap and representative upgrade from pinned pre-I1 schema through I1–I5 on fresh disposable databases. | Marker identifies only the expected schema compatibility version; it is not an applied migration list and says nothing about an external deployment until readiness runs there. |
| Node runtime | Repository Dockerfile uses `node:24-alpine`; workstation checks: Node 24.22.2. | Accepted V0.1 evidence records Node `v24.22.3` in Docker Engine 29.5.3; the current post-REN01 candidate with `npm ci` built and ran on Engine 29.5.3 with Node `v24.23.0` on 7 December 2026. | This is local image evidence for the candidate, not a provider deployment or promotion. Preserve the original V0.1 manifest and keep provider selection, grants and live runtime checks as separate gates. V6B Docker evidence (local evidence reference) · [Node release lifecycle](https://nodejs.org/en/about/previous-releases) · [NestJS supported versions](https://docs.nestjs.com/faq/versions). |

### Migration order and evidence

| File(s) | Scope | V0 treatment |
| --- | --- | --- |
| `20260805_rename_transaction_type_values.sql` | Historical enum transition before the current `expense`/`income` schema. | Not replayed in V0; requires its own matching historical source fixture. |
| `20260910_add_accounts_categories_ownership_auth.sql` | Ownership/auth schema transition; fails closed for non-empty databases. | Not replayed in V0. Never apply to a non-empty database without an approved data migration. |
| `20260911_add_apple_auth_identity_schema.sql` | Apple identity/session schema. | Included in the pinned pre-I1 fixture rather than replayed in the I1–I5 sample. |
| `20261123_add_mvp_account_base.sql`, `20261123_enable_mvp_transaction_registration.sql`, `20261123_record_mvp_balance_checks.sql` | I1 account/base and registration; I2 dated balance checks. | Applied in order to the synthetic pre-I1 fixture. |
| `20261123_recover_mvp_expenses.sql`, `20261123_audit_mvp_corrections.sql`, `20261123_correct_mvp_opening_balance.sql` | I3 recovery, I4 audit/correction, I5 opening-base history. | Applied after the synthetic I1 account setup; preservation and recorded original-base assertions pass or fail the harness. |
| `20261126_compatibility_schema_version.sql` | V0 single compatibility marker. | Applied last in the upgrade path and checked against `COMPATIBILITY_SCHEMA_VERSION`. |

Do not infer that all historical migration chains, arbitrary legacy databases, deployed roles, old app/API pairs or backward binary rollback were tested. The harness asserts its named fixture path only. A new migration must state source schema, order, checksums, lock/write behavior, preserved facts and forward recovery before its compatibility set can expand.

Use `401` for invalid/expired authority, `403` for authenticated scope or verification policy where disclosure is safe, and indistinguishable `404` for concealed/nonowned resource. Use `422` for definitively invalid submitted terms, `409` with stable codes for mismatched intent/revision or state conflict, `429` with bounded retry guidance and `503` for unavailability. An HTTP code alone is not evidence of absence of effect. A terminal no-effect verdict must be bound to the original intent and durable against a competing delayed writer. Lost response, generic 404, rate limit, expiry or unavailable DB remain uncertain. Stable error codes and optional fields require consumer tests; introduce a distinct version for incompatible authority, precision, identifier, state or error changes. Old writer access is proved or blocked before official activation. Unknown financial states degrade safely.

### Critical sequence · replay and exclusion

```mermaid
sequenceDiagram
    participant I as Authorized iOS scope
    participant A as NestJS policy and commands
    participant D as PostgreSQL
    I->>I: Protect prospective body, key and scope
    I->>A: Reserve or recover scoped generation
    A-->>I: Durable reservation handle
    I->>I: Protect handle and frozen terms
    I->>A: Explicit command or replay using handle
    A->>D: Begin and lock holder, validate lifecycle
    A->>D: Resolve scoped intent and canonical receipt
    alt Receipt already confirmed and access valid
        D-->>A: Original receipt, no new effect
    else Fresh eligible intent
        A->>D: Lock account, check snapshot and confirmation
        A->>D: Atomically commit facts, revision, audit and receipt
    else Rejected or fenced
        D-->>A: No new financial commit
    end
    A-->>I: Reply may be lost
    I->>A: GET status (never replays or creates data)
    A-->>I: Canonical outcome or unresolved
    I->>I: Recheck holder, session, environment, target and context
```

Propose explicit durable reservation before the first financial command. The server allocates a recoverable scope slot and generation for the authenticated holder, operation class and target. iOS protects the prospective request before reservation, then protects the assigned handle, exact body and key before submitting the financial command. A lost reservation acknowledgement can be recovered by read-only lookup of the authenticated scope without deriving identity from amount or similar intent. The financial command can use only a reserved active generation. It never creates or reopens one. Sealing an intent with a durable no-effect disposition and executing its effect contend on the same lock. Replacement applies only while an intent is unresolved: a new generation may replace it only after the seal proves no effect and blocks every late command. Once a terminal outcome is confirmed, any later legitimate operation is a new intent/generation with a new idempotency key; it does not replace or mutate the terminal intent. Expiry without a terminal disposition, loss of local storage and restore before reservation keep the outcome uncertain. Proven independent operations may proceed under their own scopes and guards.

Revalidate current authority and validity of any applicable proof after waiting for the admission lock. Authorized replay precedes the guards on new writes. Hold a compact terminal identity/outcome anchor independently of the canonical receipt payload. Historical I1–I5 tables use deferred foreign keys into `idempotency_keys`. A payload retention change must preserve this identity and the no-effect or committed outcome barrier, migrate references compatibly and pass replay/upgrade checks before purging anything. The approved recovery window must still return the original receipt. Test local loss before and after the reservation acknowledgement, delayed command racing with seal and new generation, and restore before reservation. Compare environment, holder, session generation, route/target, filter/page and revision immediately before any state publish or pending-item mutation after each suspension.

### Critical sequence · preview and stale revision

```mermaid
sequenceDiagram
    participant I as iOS
    participant A as API
    participant D as PostgreSQL
    I->>A: Request preview for effect and target
    A->>D: Read consistent authorized revision
    A-->>I: Bound terms and expected revision
    Note over D: Another valid command advances revision
    I->>A: Confirm original terms with intent and proof
    A->>D: Holder, intent and account locks
    D-->>A: No prior receipt, revision stale
    A-->>I: Conflict, new preview and confirmation required
    I->>I: Preserve original facts and discard incompatible reads
```

## Schema evolution, legacy, rollback and recovery

1. Inventory actual app/API/schema, old writers/roles/triggers/constraints/jobs, counts and orphan risks with read-only authorized evidence. Capture clean bootstrap separately from upgrade sequences I1–I5 and legacy shape. Baseline the old route readers/writers and app/credential namespaces. Record exactly which pairs may access the same data.
2. Stage additive columns/tables and checked migrations with unique IDs and checksums, explicit SQL order and execution role. Bound lock windows and retries. Keep applied migration identity durable and verify partial failures by invariants, not filenames. Prefer backfill in restartable batches with checkpoints and exception inventory, validate before making strict. Changes that coordinate locks must be activated across all writers at once or while writes are stopped.
3. Rehearse upgrade with synthetic pre-I1, I5 and heterogeneous legacy fixtures, including no/one/multiple accounts, bad ownership, categories and incomplete receipts. For eligible owner, choose any permitted legacy account explicitly, keep identities, preserve original records/currency/category and exclude all pre-T0 facts from the official balance. Mixed currency, ambiguous time, competing writers or unidentified ownership leave adoption blocked. Never create synthetic base or delete legacy histories. Demonstrate consistent before/after observations, receipt replay and revision behavior. Test old client/new schema and new/old candidate mismatches.
4. Activate official staging only for proved configurations. Freeze writes or deny incompatible pairs before the first new semantics. Before new commits an app/API rollback can use the prior verified compatibility set with expanded schema. After new commits allow binary rollback only if all facts, receipts, authority and writers retain semantics; otherwise hold write access and repair forward. A database rewind is disaster recovery, with explicit reconciliation of accepted facts and deletion status before reopening.
5. Contract only after declared clients/writers retire and operations approve. Run two restore drills in isolation with documented restore source and timestamps. Reconcile holder lifecycle, revoked authority, facts, revisions, receipts, provider work and integrity before opening. Inconclusive original effects stay blocked. Preserve backups independent of deployment artifacts and avoid touching the live writer. [PostgreSQL 16 PITR](https://www.postgresql.org/docs/16/continuous-archiving.html) · [OpenAPI specification](https://spec.openapis.org/oas/v3.1.1.html).
