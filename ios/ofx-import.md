# OFX import

## Source and validation

[iOS PR #25](https://github.com/lenver-hq/lenver-ios/pull/25) was merged at
[`fcaeb2b`](https://github.com/lenver-hq/lenver-ios/commit/fcaeb2b). The final
validation report records a GO for human approval within the simulator scope.
It reports 29 focused tests in two suites and one integrated UI test passing.
The integrated run used an iPhone 17 Pro simulator on iOS 26.5, Dark Mode,
accessibility text size, and en-US. Focused tests covered pt-BR and en-US
localization. The local backend used an isolated PostgreSQL instance with
synthetic data. Response-loss instrumentation existed only in the temporary
test environment.

The integrated journey selected a file through the system picker, displayed
the preview, linked a matching manual movement, confirmed the batch, recovered
the result after response loss, and refreshed balance and history. Reimport
preserved the balance of BRL 131.50. The recorded database state was revision 4,
two movements, two identities, and one source. Five intents and five receipts
include operations that created no new movements.

## Recovery and duplicate prevention

The client freezes the request and idempotency key for the logical batch.
Reservation records the account, document digest, preview token, validated
revision, and normalized decisions without storing the source file. Confirmation
revalidates the account revision and commits movements, links, identities,
revisions, and the receipt in one transaction. A rollback preserves the
reservation and removes the financial effects. A committed receipt can be
replayed after subsequent revisions.

After an ambiguous response, the client lists pending OFX intents and looks up
the receipt using the original key and account. It checks environment and
session generation around the lookup. The backend scopes access to the
authenticated holder. A missing or incompatible receipt leaves the result
unresolved. A reserved intent can be closed without the file, and a closed
key cannot be reused. The confirmation endpoint also supports clients that
have not called the reservation endpoint separately.

The institution, account, and FITID identify an imported entry. Reimport
recognizes existing identities. Incompatible identities conflict. A possible
manual match requires an explicit link to an eligible movement; importing
instead creates a separate movement. A movement cannot be linked twice.

## Supported profile

The parser accepts a restricted XML OFX banking response for one BRL checking
account, up to 65,536 UTF-8 bytes and 100 rows. Positive CREDIT and negative
DEBIT entries from 1 to 999,999,999 cents can produce movements. Repeated
FITIDs, corrections, malformed documents, and unsupported account profiles
are rejected. Date-only entries retain their civil day and are eligible only
when the whole interval is unambiguous. Timed entries require an explicit
numeric offset for usable precision. Legacy SGML and real bank exports have
not been qualified. Open Finance integration remains outside this scope.

## Open gates

Physical-device acceptance, manual VoiceOver speech, focus and navigation,
and specific TestFlight upload authorization remain pending. Release signing,
the authorized isolated staging lane, and the compatible app/API/schema pair
must be established for the distribution journey. Simulator evidence does not
establish production readiness or distribution acceptance.
