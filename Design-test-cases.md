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

## Failure cases (validation & business rules)

ID | Scenario | Input | Expected result
-- | -- | -- | --
REG-F-01 | Missing required field | email omitted | 400; field-level error “Email is required”
REG-F-02 | Invalid email format | email=somchai@ | 400; “Enter a valid email address”
REG-F-03 | Disposable email | email=user@tempmail.dev | 400; “Email domain not allowed”
REG-F-04 | Duplicate email | email already registered | 409; generic error “Account exists or not available” (no enumeration)
REG-F-05 | Duplicate username (case-insensitive) | uname=Somchai.P (exists as somchai.p) | 409; “Username not available”
REG-F-06 | Weak password: too short | pass=P@ss7! | 400; “Password must be 8–64 chars incl. upper/lower/digit/special”
REG-F-07 | Weak password: lacks special | pass=Passw0rd2025 | 400; same as above
REG-F-08 | Password mismatch | pass=Pa$$w0rd2025!, confirm=Pa$$w0rd2025? | 400; “Passwords do not match”
REG-F-09 | Username invalid chars | uname=user<>bad | 400; “Username may contain letters, numbers, . _ - only”
REG-F-10 | Username too short | uname=ab | 400; rule violation
REG-F-11 | Terms not accepted | terms=✗ | 400; “You must accept Terms”
REG-F-12 | DOB underage | dob makes age 12 | 400; “You must be at least 13 years old”
REG-F-13 | DOB future date | dob=2030-01-01 | 400; “Enter a valid date of birth”
REG-F-14 | Phone invalid | phone=+66abc123 | 400; “Enter a valid phone number (E.164)”
REG-F-15 | Phone duplicate | phone already used | 409; “Phone not available” (if uniqueness required)
REG-F-16 | Leading/trailing spaces in password | pass= Pa$$w0rd2025! | 400; “Password cannot start/end with spaces”
REG-F-17 | Common/compromised password | pass=Password123! (in deny list) | 400; “Choose a stronger password”
REG-F-18 | CSRF token missing/invalid (UI form) | no/invalid CSRF header | 403; “Request invalid or expired”
REG-F-19 | Captcha missing when required | captcha omitted after threshold | 429/400; “Complete verification”

## Edge cases (boundaries, i18n, odd but valid)

ID | Scenario | Input | Expected result
-- | -- | -- | --
REG-E-01 | Username at min length | uname=abc | Success
REG-E-02 | Username at max length | uname (30 chars) | Success; stored exactly
REG-E-03 | Email with plus-tag | email=somchai+test@example.com | Success; uniqueness based on full address
REG-E-04 | Email with IDN domain | email=user@โดเมน.ไทย | Success if IDN supported; stored in canonical form
REG-E-05 | Name with diacritics/emoji stripped policy | name=José / Somchai 😀 | Accept diacritics; reject emoji if policy says so → either success or 400 with message
REG-E-06 | Very old DOB but valid | dob=1900-01-01 | Success if age≥13; optional warning if age>120
REG-E-07 | Password just at policy threshold | Abcdef1! (8 chars) | Success
REG-E-08 | Whitespace around inputs | email= SOM@EX.COM | Trimmed; lowercased; success
REG-E-09 | High Unicode in username (policy allow?) | uname=ผู้ใช้ | If only ASCII allowed → 400; otherwise success
REG-E-10 | Rapid double-submit | Same form submitted twice within 1s | First success; second rejected as duplicate (idempotency key)
REG-E-11 | Network retry with same idempotency key | Repeat request | Single account; 200/201 idempotent response

## Security cases (abuse, privacy, transport, auth)

ID | Scenario | Input | Expected result
-- | -- | -- | --
REG-SEC-01 | HTTP (no TLS) | POST over http:// | 400/426; reject non-HTTPS; HSTS enabled
REG-SEC-02 | SQL injection in fields | uname=admin'-- | 400; no crash; WAF/log alert; no DB errors leaked
REG-SEC-03 | Script injection in name | name=<script>alert(1)</script> | 400 or stored safely; output escaped; no XSS
REG-SEC-04 | Email/username enumeration attempt | try existing vs non-existing | Same generic message/time for both paths; no timing oracle
REG-SEC-05 | Brute force registration | 50 attempts/IP/min | 429 with rate-limit headers; captcha challenge after N
REG-SEC-06 | Token leakage check | Include HTML in email with token | Token is single-use, short TTL, bound to user+client; cannot be replayed
REG-SEC-07 | Expired verification token | token expired after 24h | 400; “Link expired”; provide safe resend
REG-SEC-08 | Token reuse | click link twice | First activates; second says already used (no info leaks)
REG-SEC-09 | CSRF on register POST | Missing/invalid CSRF | 403; session invalidated; rotate tokens
REG-SEC-10 | PII in logs | Submit valid data | Verify logs redact email/phone (or partial mask), never log passwords
REG-SEC-11 | Password storage | After success | Verify bcrypt/argon2id with cost, plus application-level pepper; no plaintext
REG-SEC-12 | Weak JWT/Session cookie flags | After verification & login | Secure, HttpOnly, SameSite=Lax/Strict, short TTL, rotation on privilege change
REG-SEC-13 | Reused compromised password | Against haveibeenpwned list | 400; “Choose a stronger password”
REG-SEC-14 | Unicode confusables in username | uname=аdmin (Cyrillic a) | 400 or flagged; prevent impersonation
REG-SEC-15 | Overlong payload/DoS | 10MB form body | 413; request size limited; no crash
REG-SEC-16 | Header tampering | Missing Content-Type: application/json | 415; proper error; no parsing confusion
REG-SEC-17 | Audit trail | Any registration | Entry includes IP, UA hash, timestamp; PII masked