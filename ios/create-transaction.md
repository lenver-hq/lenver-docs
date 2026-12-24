# iOS Create Transaction

The iOS client records Expense or Income through the authenticated backend. It sends positive integer `amountMinor`, a user-owned account ID, optional category ID, and one stable idempotency key per logical operation.

The backend is authoritative for ownership, validation, persistence, and confirmed results. iOS shows `-R$` for Expense and `+R$` for Income; the sign is presentation only.

The initial implementation used a disposable demo account ID. The iOS source
also includes a separate BRL account flow in DeviceDevelopment and staging,
with an explicit opt-in for Debug staging. Production does not enable it.
Native layout, accessibility, and SwiftUI implementation details live in
[Lenver iOS](https://github.com/lenver-hq/lenver-ios).

For local candidate `1df46a6`, the History search uses automatic native
placement at accessibility text sizes. Focused simulator checks found no
overlap in the tested languages and appearances on iOS 26.5 and 27.3.
Automated VoiceOver coverage was limited to 27.3. Manual speech, focus and
navigation on 26.5 remain a separate acceptance gate.
