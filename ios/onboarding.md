# iOS native onboarding

[iOS PR #22](https://github.com/lenver-hq/lenver-ios/pull/22) was merged into
`main` at [`d1a26d6`](https://github.com/lenver-hq/lenver-ios/commit/d1a26d6).
The focal acceptance covers the first-access route and its handoff to the
existing authenticated app.

## Journey and boundaries

- Eligible first launches show the Inflexão welcome with direct authentication
  and optional exploration. The demonstration uses native tabs for balance,
  transactions and checks, with a persistent demonstration and fictional-data
  label. It makes no HTTP requests or financial writes during exploration.
- The S02 example starts at BRL 700, adds BRL 300 and subtracts BRL 120 and
  BRL 35. The calculated BRL 845 and statement BRL 800 leave BRL +45. A sample
  check does not change the transactions. Amounts use integer minor units.
- Starting an account opens the existing authentication form in a sheet with
  contextual guidance. Cancellation clears the fields and returns to the demo.
  An in-flight sign-in keeps its result visible and cannot be canceled through
  the sheet. Exiting the demo opens authentication as the main route.
- Only the first-access destination is persisted. Relaunching the demo starts
  at its first tab with fresh sample state. The existing installation marker
  recognizes a previously saved session after logout. Restored sessions and
  protected deletion take precedence, and financial eligibility still controls
  access to the authenticated Home.

## Focal evidence and remaining gates

The recorded iOS Simulator runs passed 9/9 in light appearance and 1/1 in
dark appearance with accessibility text size, with zero failures or skips.
The ten checks comprise six UI tests and four focused authentication and
storage tests. A controlled URL protocol rejects HTTP during guest exploration
and supplies synthetic responses for authentication and eligibility. Debug
with ad hoc signing and simulator Release compilation were reported complete.
These results do not validate live Apple sign-in, the backend or end-to-end
deletion.

Manual VoiceOver on the minimum runtime, full physical-device Release
acceptance, isolated staging admission and TestFlight authorization remain
open. V6B remains 38/39, D09 0/2 and V7 has not started. The existing operational
NO-GO and historical gates remain in force. No distribution authorization
follows from this focal acceptance.

See [functional traceability](../domain/functional-traceability.md) and the
[engineering verification record](../architecture/eng01/delivery-and-verification.md).
