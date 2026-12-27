# Authentication & Login Test Cases

| ID | Title | Priority | Preconditions | Test Data | Steps | Expected Result |
|----|-------|----------|---------------|-----------|-------|-----------------|
| TC-AUTH-01 | Valid login with MFA | High | Registered active user | Username: `BANK`<br>Password: `Koki`<br>OTP: `123456` | 1. Open login<br>2. Enter username `BANK` and password `Koki`<br>3. Submit credentials<br>4. Enter OTP | Redirects to dashboard; session token issued |
| TC-AUTH-02 | Lockout after failed attempts | High | Unlocked account | Username: `BANK`<br>Password: 5 invalid attempts | 1. Open login<br>2. Enter username `BANK` and an invalid password 5 times | Account locks temporarily; lockout error is shown |