# Design test cases
* Success cases
* Failure cases (validation & business rules)
* Edge cases (boundaries, i18n, odd but valid)
* Security cases (abuse, privacy, transport, auth)

## Acceptance criteria checklist
* Client + server validations aligned with identical rules.
* All success/failure/edge/security cases above are reproducible with predictable responses.
* Email verification flow works (new token, expiry, reuse).
* No sensitive data in logs; passwords hashed (argon2id/bcrypt), TLS enforced, CSRF/captcha/rate limits in place.
* Error messages don’t leak whether email/username exists.


## Success cases

ID | Scenario | Input (key fields) | Expected result
-- | -- | -- | --
REG-S-01 | Minimal valid set | name=Somchai Prasert, uname=somchai.p, email=somchai.p@example.com, pass=Pa$$w0rd2025!, confirm=Pa$$w0rd2025!, dob=1995-05-10, phone=+66812345678, terms=✓ | 200/201; user created in pending_verification; verification email sent; audit log entry
REG-S-02 | Unicode name | name=สมชาย ประเสริฐ … (other valid) | Same as S-01; name stored correctly (Unicode preserved)
REG-S-03 | Username with separators | uname=user_name-01 | Created; username normalized per policy; shown as entered
REG-S-4 | Email uppercased input | email=SOMCHAI.P@EXAMPLE.COM | Stored lowercased; uniqueness checks are case-insensitive
REG-S-05 | Phone local accepted format (if allowed) | phone=0812345678 | Stored normalized to E.164 (e.g., +66812345678)
REG-S-06 | Leading/trailing spaces trimmed | name= Somchai , email= somchai.p@example.com | Trimmed before validation; success
REG-S-07 | Strong max-length boundary | pass length=64 | Success; stored hashed/peppered; not logged in plain text
REG-S-08 | No phone collected (optional) | phone omitted | Success if phone optional
REG-S-09 | Resend verification | After S-01, user requests resend | New token issued; old token invalidated; email sent; rate-limit respected


</tbody>