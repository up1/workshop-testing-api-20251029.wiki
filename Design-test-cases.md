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
