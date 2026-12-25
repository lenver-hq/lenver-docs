# Lenver Docs

Technical documentation for Lenver, a personal finance project focused on recording transactions and understanding account history.

- [Lenver Backend](https://github.com/lenver-hq/lenver-backend)
- [Lenver iOS](https://github.com/lenver-hq/lenver-ios)

## Case study

[Lenver — Engineering reliable financial transaction recovery](case-studies/lenver/README.md)

## OFX import · iOS PR #25

[iOS PR #25](https://github.com/lenver-hq/lenver-ios/pull/25) was merged at
[`fcaeb2b`](https://github.com/lenver-hq/lenver-ios/commit/fcaeb2b). The final
validation report records 29 focused tests and one integrated simulator journey
passing. The journey covered native file selection, review, explicit linking,
confirmation, recovery after a lost response, and reimport without duplicate
movements. See the [OFX import record](ios/ofx-import.md) for the supported
profile and recovery rules.

Physical-device acceptance, manual VoiceOver evaluation, and TestFlight
authorization remain pending. Simulator evidence does not qualify distribution
or real bank exports.

## Implementation status

The local candidates `2b6d9cd` (backend) and `1df46a6` (iOS) have scoped
synthetic runtime and History accessibility evidence. They have no recorded
publication or Release acceptance. See the
[candidate evidence and gates](architecture/eng01/delivery-and-verification.md#local-candidates--24-december-2026).

The published source includes email/password authentication, Sign in with Apple and explicit account linking, authenticated and idempotent writes, and the I1–I5 financial journey. The iOS account journey is enabled in DeviceDevelopment and non-Debug staging builds, with explicit opt-in in Debug staging; it is not enabled by the production environment. It covers a BRL opening balance, account history, dated balance checks, retroactive expense recovery, and audited corrections.

Live deployment, legacy-data adoption, and Apple capability and physical-device checks have separate verification requirements. The [backend OpenAPI contract](https://github.com/lenver-hq/lenver-backend/blob/main/openapi.yaml) describes the published API.

### Source checkpoint · 18 December 2026

[iOS PR #17](https://github.com/lenver-hq/lenver-ios/pull/17) is merged at [`c7c18ff`](https://github.com/lenver-hq/lenver-ios/commit/c7c18ff9116fb266aaa724c2629a20991dc5ece8), and [Backend PR #15](https://github.com/lenver-hq/lenver-backend/pull/15) is merged at [`c950c70`](https://github.com/lenver-hq/lenver-backend/commit/c950c70aecf7283c9f38d7017c6dbbcc5622f062). The backend candidate's recovery and deletion/J/K suites recorded 8/8 and 12/12 without skips; the eight technical review findings were addressed and the final technical opinion was GO for integration. iOS PR #17 records a focused I1B simulator run (1/1) and scoped interface/accessibility checks. These candidate results were not rerun after merge during this documentation update; they are not Product acceptance or operational qualification. V6B remains 38/39, D09 0/2, and V7 has not started. Active-lane writer/job qualification, independent J/K custody, real restore exercises, and operational approval remain pending. Those recovery dependencies do not block independent MVP delivery. See the [engineering verification record](architecture/eng01/delivery-and-verification.md) and [Confluence technical status](https://ghcferrari75.atlassian.net/wiki/spaces/Lenver/pages/655361/Engenharia+Estado+t%C3%A9cnico+e+arquitetura).

#### Historical source checkpoint · 10 December 2026

[Backend PR #13](https://github.com/lenver-hq/lenver-backend/pull/13) and [iOS PR #15](https://github.com/lenver-hq/lenver-ios/pull/15) are merged into `main`. See the [engineering verification record](architecture/eng01/delivery-and-verification.md) for source provenance, focal V3/V44B simulator outcomes, reported test counts and remaining gates. This checkpoint does not close integrated V6-B acceptance, full accessibility conformance, physical Release or distribution. The approved product scope remains manual C+A; legacy adoption remains disabled pending its existing acceptance criteria. Real Open Finance integration remains post-MVP.

## Approved functional modeling

- [MF01.1 domain, relationships and invariants](domain/functional-model.md)
- [Bilingual glossary and UX terms](domain/glossary.md)
- [A01–A12 decisions and S01–S11 scenarios](domain/functional-scenarios.md)
- [MF02 use-case catalog and editable UML](domain/use-cases.md)
- [MF03.1 v1.0.0 behavioral model](domain/behavior.md)
- [Traceability, implementation evidence and open validation](domain/functional-traceability.md)

The models record approved product behavior. The technical documents below describe implementation at their respective delivery stages. Release and operational validation have separate evidence.

The native first-access journey and its focal simulator evidence are recorded
in [functional traceability](domain/functional-traceability.md#native-first-access--pr-22)
and the [iOS onboarding delivery](ios/onboarding.md).

## Technical and historical documents

- [ENG01 engineering baseline · v1.0 consolidated](architecture/eng01/README.md)
- [Authentication architecture](architecture/authentication.md)
- [Transactions API](api/transactions.md)
- [PostgreSQL schema and ownership](database/postgresql-schema.md)
- [Early implementation domain snapshot](domain/domain-definition.md)
- [Backend idempotency](backend/idempotency-strategy.md)
- [iOS transaction creation](ios/create-transaction.md)
- [iOS native onboarding](ios/onboarding.md)
- [I3 retroactive expense recovery](architecture/i3-delivery.md)
- [I4 audited corrections and check replacement](architecture/i4-delivery.md)
- [I5 opening balance corrections and verification](architecture/i5-delivery.md)

## Documentation policy

Private product decisions, planning, and evidence are maintained in Brazilian Portuguese in Confluence. This repository is intended for selected public documentation in English after editorial and sensitivity review. The approved bilingual glossary governs term equivalence. The functional models above are the curated English reference for the approved baseline.
