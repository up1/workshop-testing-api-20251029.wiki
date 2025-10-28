# Feature :: Register process

### Business process (happy path)
1. User opens Register page
2. User enters: Full name, Username, Email, Phone, Password, Confirm Password, Date of Birth, accepts Terms
3. Client-side validations highlight obvious issues (format/required)
4. Submit → Server-side validation (uniqueness, rules)
5. Account record created in pending_verification state
6. Verification email (and/or SMS OTP) sent
7. User verifies → account becomes active
8. Audit/logging and welcome flow

### Validation rules
* Username: 3–30 chars, letters/numbers/._-, must be unique (case-insensitive).
* Email: RFC-compliant; must be unique (case-insensitive); deny known disposable domains.
* Phone: E.164 format (e.g., +66812345678) or local pattern allowed; must be unique if collected.
* Password: 8–64 chars, at least 1 uppercase, 1 lowercase, 1 digit, 1 special; deny common/compromised passwords; no leading/trailing spaces.
* Confirm Password: must match Password exactly.
* Full name: 1–100 chars; Unicode allowed (e.g., Thai); trim spaces; no control chars.
* DOB: user must be ≥ 13 years old; valid date; not in the future.
* Terms: must be explicitly accepted.
* Security: CSRF protection, email verification token TTL=24h, OTP (if used) rate limited, IP/device rate limits, captcha after N attempts, strong error messages (no enumeration), all sensitive data at rest encrypted, transport over HTTPS only.
* Internationalization: Unicode inputs supported; normalize and store canonical forms (email lowercased local+domain, NFC on names).