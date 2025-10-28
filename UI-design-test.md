## User opens Register page

ID | Scenario | Inputs / Preconditions | Steps | Expected Result
-- | -- | -- | -- | --
REG-PG-01 | Page loads over HTTPS | Direct URL http://…/register | Navigate | Redirect to https://; HSTS; no mixed content
REG-PG-02 | Page renders core UI | None | Navigate | Title “Register”; all fields + Submit + Terms visible; primary CTA disabled until valid
REG-PG-03 | Initial state & defaults | None | Navigate | Empty fields; no errors; password hidden; Terms unchecked
REG-PG-04 | CSRF token present | Logged-out session | Inspect network/devtools | CSRF token is set (meta or cookie) and attached to next POST
REG-PG-05 | Performance | Cold load | Navigate | LCP ≤ 2.5s; no JS errors
REG-PG-06 | Accessibility baseline | None | Navigate | Labels correctly bound, inputs have aria-invalid toggling, tab order logical
REG-PG-07 | Responsive layout | Viewport 360×640 | Navigate | Form usable without horizontal scroll
REG-PG-08 | Cache & back/forward | From any page | Load → Back → Forward | Form state not unintentionally cached (policy-based)

## User enters details

ID | Scenario | Inputs / Preconditions | Steps | Expected Result
-- | -- | -- | -- | --
REG-IN-01 | Accept valid Thai/Latin name | สมชาย ประเสริฐ | Type | Value accepted; trimmed; no error
REG-IN-02 | Trim spaces | ␠␠Somchai␠ | Type | Stored as Somchai; no leading/trailing whitespace
REG-IN-03 | Username valid charset | user_name-01 | Type | Accepted; inline hint shows allowed chars . _ -
REG-IN-04 | Username too short | ab | Type | Inline error after blur: “Min 3 chars”
REG-IN-05 | Email case handling | SOM@EXAMPLE.COM | Type | Accepted; displayed as entered; (note: server will lowercase)
REG-IN-06 | Email with plus-tag | som+qa@example.com | Type | Accepted
REG-IN-07 | Phone E.164 | +66812345678 | Type | Accepted; may auto-format
REG-IN-08 | Phone local format | 0812345678 | Type | Accepted if policy allows; shows normalized preview
REG-IN-09 | Password complexity pass | Pa$$w0rd2025! | Type | Strength meter ≥ required; no error
REG-IN-10 | Password complexity fail | password | Type | Inline error lists missing rules
REG-IN-11 | Confirm mismatch | Pass=Abcdef1!, Confirm=Abcdef1? | Type | Inline error: “Passwords do not match”
REG-IN-12 | DOB valid adult | 1995-05-10 | Pick | Accepted
REG-IN-13 | DOB underage | Today makes age 12 | Pick | Inline error: “You must be at least 13”
REG-IN-14 | Terms required | Leave unchecked | Click Submit | Prevent submission; inline error near checkbox
REG-IN-15 | Show/Hide password | Any | Toggle eye icon | Text toggles visibility without clearing value
REG-IN-16 | Paste handling | Paste password/confirm | Paste | Allowed; validation still applies

## Client-side validations highlight obvious issues

ID | Scenario | Inputs / Preconditions | Steps | Expected Result
-- | -- | -- | -- | --
REG-CL-01 | Required fields | Leave Email blank | Blur field | Shows “Email is required”; aria-invalid=true; error linked via aria-describedby
REG-CL-02 | Email format | somchai@ | Blur | “Enter a valid email address”
REG-CL-03 | Username invalid char | user<>bad | Blur | “Only letters, numbers, . _ -”
REG-CL-04 | Password policy summary | Passw0rd2025 (no special) | Blur | Error lists unmet rules; meter reflects failure
REG-CL-05 | Real-time clear on fix | Fix invalid email | Type | Error disappears immediately after valid input
REG-CL-06 | Scroll-to-first-error | Many invalid fields | Click Submit | Page scrolls/focuses first invalid field
REG-CL-07 | Localization | Set locale=th-TH | Trigger errors | Messages appear in Thai; numbers/date localized
REG-CL-08 | No secret leakage | Existing email attempt | Client-only | Error messages generic; no “already registered” on client
REG-CL-09 | Debounce | Type quickly in Email | Type fast | Validation does not thrash UI; debounce ≥300ms
REG-CL-10 | Block leading/trailing spaces password | ␠Pa$$w0rd2025!␠ | Blur | Inline error: “No leading/trailing spaces”

## Submit → Server-side

ID | Scenario | Inputs / Preconditions | Steps | Expected Result
-- | -- | -- | -- | --
REG-SRV-01 | Happy path | All valid; Terms=✓ | Click Submit | 201 Created; account pending_verification; banner “Check your email”
REG-SRV-02 | Duplicate email | Email already exists | Submit | 409; generic error (no enumeration); field-level highlight on Email
REG-SRV-03 | Duplicate username (case-insensitive) | Somchai.P exists as somchai.p | Submit | 409; “Username not available”
REG-SRV-04 | Disposable email blocked | user@tempmail.dev | Submit | 400; “Email domain not allowed”
REG-SRV-05 | Compromised password | In pwned list | Submit | 400; “Choose a stronger password”
REG-SRV-06 | CSRF invalid | Tamper/missing token | Submit | 403; error page; new token issued on reload
REG-SRV-07 | Rate limit / captcha | ≥N failed submits/IP | Submit | 429; captcha challenge; headers include limit info
REG-SRV-08 | Phone duplicate | Phone in use | Submit | 409; generic contact-in-use error
REG-SRV-09 | Idempotent retry | Resubmit with same Idempotency-Key | Double-submit | Single account; second response mirrors first
REG-SRV-10 | Server error resilience | Force 500 (mock) | Submit | Friendly error; no data loss; retry CTA
REG-SRV-11 | Verification email sent | Happy path | Submit | Email job queued; show “Resend link” with cooldown
REG-SRV-12 | Localization server errors | Locale=th-TH | Trigger 409 | Server errors localized; i18n consistent
REG-SRV-13 | Security headers | Happy path | Inspect response | Cache-Control: no-store, no PII in payload, no password echoes
REG-SRV-14 | Logging & privacy | Happy path | Submit | Audit entry with masked PII; no secrets in logs
