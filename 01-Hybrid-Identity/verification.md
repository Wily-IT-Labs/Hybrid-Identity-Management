# Ticket 1061 • Verification record

**Objective** — Prevent new sign-ins while preserving the test account.

- [x] Verify Enabled = False on DC01.
- [x] Request a delta cycle and record Success.
- [x] Confirm that Entra acknowledged session revocation.
- [x] Observe a rejected sign-in in a fresh browser session.
- [ ] Verify Account enabled = No and On-premises sync enabled = Yes in Entra.
- [ ] Match the failed interactive sign-in to the test time. Record the error code and failure reason.

## Decision

Code 50057 indicates a disabled account. If the event reports a lockout or another cause, document it separately and verify the account state before closing the ticket. A failed sign-in alone does not establish that every existing application session ended.

## Publication notes

This record summarizes lab observations. Original screenshots stay private to protect tenant and account identifiers.

[Microsoft sign-in error reference](https://learn.microsoft.com/en-us/entra/identity-platform/reference-error-codes) · [Revoking access](https://learn.microsoft.com/en-us/entra/identity/users/users-revoke-access)
