# BUG-001: Daily transfer limit allows exact cap + 1 cent

- **Severity / Priority:** High / High
- **Environment:** Web staging (mocked core API)
- **Preconditions:** User daily limit is R10,000.00; R9,999.99 already sent today.
- **Steps to Reproduce:**
  1. Initiate transfer of R0.02.
  2. Confirm payment.
- **Expected Result:** Rejected with daily limit error.
- **Actual Result:** Transfer succeeded; daily total reached R10,000.01.
- **Evidence:** `mock-response-200.json` (sanitized)