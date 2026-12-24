# Lenver | Recovering a financial entry after a lost response

Lenver is a native iOS personal-finance MVP for people who track spending manually. In a **local synthetic harness**, the API committed a R$10.00 income entry and an HTTPS proxy dropped the response. After relaunch and sign-in, the app recovered the original receipt. PostgreSQL showed one income entry and a final balance of **R$855.00**. [Engineering evidence](EVIDENCE.md#lost-response-test)

**Gabriel Ferrari** · Product modeling, iOS and backend engineering · December 2026

## Engineering decision

The app preserves the original submission before sending it. A timeout leaves the outcome pending until the authenticated holder retrieves the canonical receipt or explicitly resubmits the same key and terms. PostgreSQL commits the entry, account revision and receipt together. A reused key with different terms returns a conflict. [Idempotency ADR](https://github.com/lenver-hq/lenver-docs/blob/67988c8caaff96e076c2cb02fed540cd6f0ebb2c/adr/0004-idempotency-transactions.md) · [Account revision ADR](https://github.com/lenver-hq/lenver-docs/blob/67988c8caaff96e076c2cb02fed540cd6f0ebb2c/adr/0006-mvp-account-revision-and-coverage.md)

### The recovery path

1. A synthetic account opens at R$900.00 and records a R$55.00 expense. The API commits R$10.00 in income. The test proxy drops the reply after commit.
2. The app shows a pending confirmation across relaunch. A second holder cannot see it. The original holder signs back in and retrieves the receipt through a read-only lookup.
3. The proxy compares the original key, request bytes and receipt. Database readback shows one expense, one income, two transaction receipts and revision 3. The balance is R$900.00 − R$55.00 + R$10.00 = **R$855.00**.

<p>
  <img src="assets/submission-pending-pt-br.png" width="220" alt="Pending confirmation after response loss, with lookup and resubmission actions">
  <img src="assets/receipt-recovered-pt-br.png" width="220" alt="Recovered confirmation with the transaction identifier and a single income entry">
</p>

*Pending confirmation and recovered receipt from the same synthetic run. The standard backend composition failed registration in this run. The harness supplied signed synthetic admission and test-only evidence-store composition.* [Run details](EVIDENCE.md#lost-response-test)

## Product and architecture

The MVP helps people resume tracking after a gap without finding every missing receipt first. It covers one personal BRL account, manual income and expenses, searchable history, dated balance checks and auditable corrections. Bank imports, payments and multi-device offline sync remain outside the MVP. [Functional scenarios](https://github.com/lenver-hq/lenver-docs/blob/67988c8caaff96e076c2cb02fed540cd6f0ebb2c/domain/functional-scenarios.md) · [Domain model](https://github.com/lenver-hq/lenver-docs/blob/67988c8caaff96e076c2cb02fed540cd6f0ebb2c/domain/functional-model.md)

| Component | Responsibility |
| --- | --- |
| SwiftUI | Native Home, Transactions and Review destinations. The app protects pending submissions locally and scopes them to the holder and environment. |
| NestJS | TypeScript modular monolith with an OpenAPI contract. The API validates input, checks ownership and coordinates idempotent writes. |
| PostgreSQL | Authoritative balances in integer cents. Locks and expected revisions protect writes. Receipts and financial effects commit atomically. |

[Architecture](https://github.com/lenver-hq/lenver-docs/blob/67988c8caaff96e076c2cb02fed540cd6f0ebb2c/architecture/eng01/architecture.md) · [API contract](https://github.com/lenver-hq/lenver-backend/blob/d4295c1678f2b213c2709b0fcec2ab289c2c0609/openapi.yaml)

The experience grew from transaction entry to history and dated review. In the synthetic balance check, a reported R$800.00 and calculated R$855.00 produced a +R$55.00 discrepancy. The check preserved the financial entries. Corrections retain the original record and require confirmation. [Balance-check evidence](EVIDENCE.md#dated-balance-check)

<p>
  <img src="assets/home-en-us.png" width="220" alt="Home in English showing the balance and actions in Dark Mode">
  <img src="assets/balance-check-pt-br.png" width="220" alt="Dated balance check in Portuguese showing the reported balance and discrepancy">
  <img src="assets/history-xxxl-en-us.png" width="220" alt="Transaction history in English with accessibility text size">
</p>

*Home, dated review and History at accessibility text size. Captures come from separate simulator scenarios.* [Capture provenance](EVIDENCE.md#screenshots)

## My responsibility in AI-assisted development

I used AI assistance during development. I owned the product scope, financial invariants and architecture decisions, reviewed proposed changes against the contracts and migrations, and decided which changes to accept. I validated the recovery path against the UI, proxy observations and PostgreSQL readback. I also reviewed accessibility findings and recorded the limits of the available evidence.

My implementation work spans persistent recovery in SwiftUI, revisioned writes and canonical receipts in NestJS and PostgreSQL, and the HTTPS fault-injection fixture. [iOS recovery](https://github.com/lenver-hq/lenver-ios/commit/c54345b4c7fb2a3d7fcbb14b51b183220a18c382) · [API and fixture](https://github.com/lenver-hq/lenver-backend/commit/3cbbc947abebce34d31cc639b5886ae4e8987f23) · [Domain model](https://github.com/lenver-hq/lenver-docs/commit/2a6cea91ffe2ff516394324929542f77b63e43af)

## Verification and remaining work

Swift and Jest unit tests cover state and service logic. HTTP tests cover validation and authorization. Disposable PostgreSQL integration tests cover concurrent replay, rollback and ownership. XCUITest exercises the HTTPS response-loss journey. The focal run passed 1/1 on iOS 26.5 with zero skips. [Test sources and historical results](EVIDENCE.md#test-strategy-and-source-references)

The local harness used verified TLS and separate database roles. Pending submissions use iOS Data Protection. Native search placement was adjusted for accessibility text sizes, with focused layout checks on iOS 26.5 and 27.3. Automated VoiceOver covered 27.3. Manual speech and focus verification on 26.5 remains open. [Security design](https://github.com/lenver-hq/lenver-docs/blob/67988c8caaff96e076c2cb02fed540cd6f0ebb2c/architecture/eng01/security-and-privacy.md) · [Accessibility evidence](EVIDENCE.md#accessibility)

The evidence establishes local synthetic recovery and balance-check behavior. Participant evaluation, adoption metrics and production outcomes remain unverified. Legacy-account adoption stays off by default. The next release milestone requires compatible app/API/schema revisions, an isolated staging environment, a signed physical iPhone journey and separate TestFlight approval. Operational restore drills remain open. [Status and acceptance limits](EVIDENCE.md#status-and-acceptance) · [Evidence index](EVIDENCE.md)
