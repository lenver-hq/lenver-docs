# Lenver · Evidence and source index

Evidence through **24 December 2026**. Results come from preserved project records. GitHub links pin source revisions where possible. Local run artifacts are identified by their original paths. Access to repository records depends on repository permissions.

## GitHub starting points

- [Engineering verification and source checkpoints](https://github.com/lenver-hq/lenver-docs/blob/67988c8caaff96e076c2cb02fed540cd6f0ebb2c/architecture/eng01/delivery-and-verification.md)
- [iOS PR #17](https://github.com/lenver-hq/lenver-ios/pull/17) and [backend PR #15](https://github.com/lenver-hq/lenver-backend/pull/15) record source integration and focused validation.
- [Idempotency ADR](https://github.com/lenver-hq/lenver-docs/blob/67988c8caaff96e076c2cb02fed540cd6f0ebb2c/adr/0004-idempotency-transactions.md) and [account revision ADR](https://github.com/lenver-hq/lenver-docs/blob/67988c8caaff96e076c2cb02fed540cd6f0ebb2c/adr/0006-mvp-account-revision-and-coverage.md) explain the financial invariants.
- [Functional scenarios](https://github.com/lenver-hq/lenver-docs/blob/67988c8caaff96e076c2cb02fed540cd6f0ebb2c/domain/functional-scenarios.md) connect the product behavior to verification.

## Lost-response test

**Run:** `MvpAccountIntegrationTests/testI1BRegistersAndRecoversCommittedSendAcrossRelaunchOverHTTPS`. Debug on iPhone 17 Simulator, iOS 26.5, against a local NestJS harness and disposable PostgreSQL 16.16. The iOS revision was `1df46a6c0aa045d9d49e26c85352d264c4d2e03b`. The harness used backend source `70837ee9138bef7a6ecd5322f62e6afb3408e4e4` with test-only evidence-store composition and signed synthetic admission. **1 passed, 0 failed, 0 skipped.** The standard composition of that backend image failed synthetic registration, so the integrated result belongs to the harness. A separate runtime qualification is recorded below.

| Independent observation | Recorded result |
| --- | --- |
| XCUITest | The pending state survived relaunch and was hidden under the second holder. The original holder retrieved the receipt on signing back in. A further relaunch showed the same balance and two distinct entries. |
| HTTPS proxy | The proxy discarded the second write’s response after commit. It compared the original key, request bytes and canonical receipt during recovery. |
| PostgreSQL readback | Opening balance `90000` cents, one expense of `5500` cents, one income of `1000` cents, computed balance `85500` cents, revision `3`, two transaction receipts, zero movements for the second holder. The opening receipt is recorded separately in the canonical intent linkage. |

**Original records** under `outputs/Lenver-Validacao-Integrada-Local-2026-12-24/` are `relatorio.md`, `i1b-integrado.xcresult`, `i1b-summary.json`, `harness-api-selado.log`, `postgres-i1b-readback.txt` and `postgres-readback-final.txt`. The earlier independently documented run in iOS PR #17 also recorded receipt recovery and a final balance of R$855.00. [iOS PR #17](https://github.com/lenver-hq/lenver-ios/pull/17) · [I1-B delivery and isolated reproduction](https://github.com/lenver-hq/lenver-docs/blob/67988c8caaff96e076c2cb02fed540cd6f0ebb2c/architecture/i1-b-delivery.md)

To reproduce the scenario, use the published I1-B setup with compatible source revisions, two synthetic identities, a dedicated simulator and a disposable PostgreSQL database. The fixture drops the second entry’s HTTPS reply after commit. Compare the original and recovered receipt and read back the two entries, account revision and balance. The original harness adds its own admission setup. The integration setup recreates the test schema. [HTTPS fault-injection fixture](https://github.com/lenver-hq/lenver-backend/blob/d4295c1678f2b213c2709b0fcec2ab289c2c0609/test/fixtures/i1b-https.cjs) · [XCUITest source](https://github.com/lenver-hq/lenver-ios/blob/68f17f8bd61edb7ffbfad48adae1c8177964c11e/LenverUITests/MvpAccountIntegrationTests.swift)

## Dated balance check

In the same fixture, the holder reported `80000` cents. Readback recorded `85500` calculated at the cutoff, a `+5500` cent difference, one persisted check and one check receipt at revision `4`. The initial supplementary runs hit a monetary-format assertion and a selector ambiguity. The final **read-only** relaunch test passed **1/1, zero skips**, and the database confirmed a single saved check. The result combines the observed write and independent readback. [Persisted check capture](assets/balance-check-pt-br.png)

Original records in `outputs/Lenver-Validacao-Integrada-Local-2026-12-24/` are `i2-conferencia-recheck.xcresult`, `i2-leitura.xcresult`, `i2-leitura-summary.json` and `postgres-readback-check.txt`.

## Durable intent and concurrency

The 4 December V4.4B closeout recorded 30 passing focused Swift tests and five simulator HTTPS journeys with disposable PostgreSQL 16.14. They exercised reservation response loss, restoration after loss of protected local state, explicit same-intent resubmission, canonical receipt recovery after commit, closure with zero effect and rejection of a late write, and renewed confirmation after a stale preview. The focused post-commit scenario recorded one execution, one movement and one receipt. PostgreSQL integration separately covered rollback, concurrent submissions, mismatched requests and holder isolation. This is historical evidence tied to the tested revisions. [Write intent migration](https://github.com/lenver-hq/lenver-backend/blob/84d82c711b0136042b057b75e71ff5252ae7267b/migrations/20261203_v44b_durable_intents.sql) · [S07 acceptance scenarios](https://github.com/lenver-hq/lenver-docs/blob/67988c8caaff96e076c2cb02fed540cd6f0ebb2c/domain/functional-scenarios.md)

Original record is `outputs/Lenver-V4.4-2026-12-03/relatorio.md`, under *Validação integrada de encerramento V4.4B*. Key artifacts under `evidencias/encerramento-integrado/` are `swift-summary.json`, `recibo-summary.json`, `recibo-state.json`, `perda-recuperacao-state.json`, `encerramento-state.json` and `revisao-state.json`.

## Test strategy and source references

| Level | Reference |
| --- | --- |
| Swift unit and API-client tests | [Swift tests at the 18 December iOS revision](https://github.com/lenver-hq/lenver-ios/tree/68f17f8bd61edb7ffbfad48adae1c8177964c11e/LenverTests) |
| Backend unit and HTTP contract tests | [Backend test strategy and execution entry points](https://github.com/lenver-hq/lenver-backend/blob/d4295c1678f2b213c2709b0fcec2ab289c2c0609/README.md) · [HTTP contract](https://github.com/lenver-hq/lenver-backend/blob/d4295c1678f2b213c2709b0fcec2ab289c2c0609/openapi.yaml) |
| Integration and upgrade | [Financial integration suite](https://github.com/lenver-hq/lenver-backend/blob/d4295c1678f2b213c2709b0fcec2ab289c2c0609/test/mvp-check.integration-spec.ts) · [Backend recovery integration PR](https://github.com/lenver-hq/lenver-backend/pull/15) |
| Simulator, fixtures and release gates | [ENG01 delivery and verification](https://github.com/lenver-hq/lenver-docs/blob/67988c8caaff96e076c2cb02fed540cd6f0ebb2c/architecture/eng01/delivery-and-verification.md) · [Requirements traceability](https://ghcferrari75.atlassian.net/wiki/spaces/Lenver/pages/11141183) |

The 23 December backend qualification associated with `a63b678` recorded **310/310 unit tests, 166/166 primary integration tests and 3/3 upgrade tests**, with 42 conditional cases exercised separately. The run predates the runtime image change and does not qualify that image. Original record is `outputs/Lenver-Estabilizacao-Focal-Integracao-Backend-2026-12-23/relatorio.md`. [Backend qualification change](https://github.com/lenver-hq/lenver-backend/commit/a63b678a2695e3cb820b9e2359b6e902fc5e1a6a)

## Security and runtime boundaries

The integrated harness used loopback HTTPS, a test CA trusted by the dedicated simulator, three distinct database roles and PostgreSQL connections verified over TLS 1.3. The record shows rejection of an incorrect hostname and unauthenticated access. Email delivery and the Apple provider were outside the exercise. The later `2b6d9cdc8a8a0151167019c10cbe34589ef5885c` source matches an independently qualified synthetic runtime composition. Its separate run recorded fail-closed admission and readiness checks. The financial journey above remains evidence for its original harness. Production-provider operation, independent restore evidence, and active-environment writer and job coverage remain open. [Runtime qualification checkpoint](https://github.com/lenver-hq/lenver-backend/blob/6dd4141335c45aaa0fefe4dc64b629edded199d1/README.md) · [Security and privacy architecture](https://github.com/lenver-hq/lenver-docs/blob/67988c8caaff96e076c2cb02fed540cd6f0ebb2c/architecture/eng01/security-and-privacy.md)

Original records are `outputs/Lenver-Validacao-Integrada-Local-2026-12-24/local-boundary.txt`, `outputs/Lenver-Runtime-Focal-Resume-2026-12-24/parecer.md` and `outputs/Lenver-Sincronizacao-Documental-2026-12-24/evidencias-e-limites.md`.

## Accessibility

The candidate used automatic placement for native History search at accessibility text sizes. The test measured intersections between the visible search field and transaction rows. Eight localized layout cases passed across iOS 26.5 and 27.3 and Light and Dark appearances, with zero skips. The control with always-visible search reproduced the overlap. Automated VoiceOver ran on 27.3. Speech, focus and navigation were unverified in the manual iOS 26.5 attempt. A separate simulator probe verified localized transaction entry feedback and the shorter native-sheet title in both languages at standard and XXXL text sizes. [History search PR](https://github.com/lenver-hq/lenver-ios/pull/19) · [Audit scope and limits](https://github.com/lenver-hq/lenver-ios/blob/472ebda38b1bfe6837824c9e46950245a1bf847f/docs/ACCESSIBILITY_AUDIT_LIMITATIONS.md) · [History at XXXL](assets/history-xxxl-en-us.png)

Original records are `outputs/Lenver-History-XXXL-2026-12-23-Focal-Validation/parecer-focal.md` and `outputs/Lenver-Formulario-Movimentacao-472ebda/parecer.md`.

## Screenshots

All five PNGs are original simulator captures with synthetic data. The exported XCTest attachment names identify the original frames.

| Capture | Original artifact |
| --- | --- |
| [Home, en-US Dark Mode](assets/home-en-us.png) | `Lenver-Native-Visual-Foundation-2026-12-12/home-history/verified/accessibility-localization-2026-12-16/home-en-us.png`, iOS 26.5 localization fixture |
| [Pending confirmation, pt-BR](assets/submission-pending-pt-br.png) | `i1b-integrado.xcresult`, attachment `Confirmação pendente`, iOS 26.5 |
| [Recovered receipt, pt-BR](assets/receipt-recovered-pt-br.png) | `i1b-integrado.xcresult`, attachment `Recuperação confirmada após novo login`, iOS 26.5 |
| [Persisted dated check, pt-BR](assets/balance-check-pt-br.png) | `i2-leitura.xcresult`, attachment `Conferência lida após reabrir o app`, iOS 26.5 |
| [History at XXXL, en-US](assets/history-xxxl-en-us.png) | `Lenver-History-XXXL-2026-12-23-Focal-Validation/attachments/27.3-Light/95935898-0594-434F-BE28-F7AD43EFB292.png`, iOS 27.3 |

## Status and acceptance

OP-023 is formally accepted for the case-study narrative linking the problem, decisions, evidence, implementation, and limitations. The preserved Master Checklist v30 and 24 December reconciliation recorded OP-023 as pending at that time. Participant evaluation and product metrics remain unverified. The evidence establishes focused local behavior. The signed StagingRelease Archive and approved physical-device launch cover signing and launch. Full physical Release acceptance, minimum-runtime manual VoiceOver, isolated staging admission, authorized TestFlight upload, and production restore and promotion remain separate gates. [Master Checklist · OP-023](https://ghcferrari75.atlassian.net/wiki/spaces/Lenver/pages/9699329) · [MVP PRD](https://ghcferrari75.atlassian.net/wiki/spaces/Lenver/pages/11042817) · [MVP SRS](https://ghcferrari75.atlassian.net/wiki/spaces/Lenver/pages/11501580) · [Roadmap](https://ghcferrari75.atlassian.net/wiki/spaces/Lenver/pages/688129)
