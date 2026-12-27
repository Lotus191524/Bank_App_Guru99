# Transfers & Payments Test Cases

- **TC-TRF-01 (High) — Same-currency EFT within limit:** Verify balance decreases by exact amount + fee, transaction history records `COMPLETED`, and recipient/ledger reference is generated.
- **TC-TRF-02 (High) — Insufficient funds:** Confirm transfer is rejected, no ledger entry is created, and balance stays unchanged.
- **TC-TRF-03 (Medium) — Double-click submit:** Confirm idempotency prevents two debits for one payment intent.