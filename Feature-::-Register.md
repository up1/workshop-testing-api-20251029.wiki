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

### Flowchart
```mermaid
flowchart TD
    %% Entry
    A([Start]) --> B[Open Register page]

    %% Input
    B --> C["Enter: Full name, Username, Email, Phone, Password, Confirm Password, Date of Birth<br/>+ Accept Terms"]

    %% Client-side validation
    C --> D{"Client-side validation OK?"}
    D -- "No" --> D1["Highlight format/required errors<br/>Keep user on form"]
    D1 --> C
    D -- "Yes" --> E[Submit form]

    %% Server-side gate: rate limit
    E --> F{"Rate-limit check passed?"}
    F -- "No" --> F1["Return 429 / cooldown message"]
    F1 --> C
    F -- "Yes" --> G{"Server-side validation:<br/>• Uniqueness (username/email/phone)<br/>• Policy rules (password, age, terms)"}

    %% Server-side validation
    G -- "No" --> G1["Return field-level errors"]
    G1 --> C
    G -- "Yes" --> H["Create Account record<br/>status = pending_verification"]

    %% Notifications (can be one or both)
    H --> I[Send verification email]
    H --> J[Send SMS OTP]

    %% User verification
    I --> K[User clicks verify link]
    J --> K2[User enters OTP]
    K --> L{"Verification valid & not expired?"}
    K2 --> L

    L -- "No" --> L1["Show invalid/expired message<br/>Offer resend/retry"]
    L1 --> H

    L -- "Yes" --> M[Set status = active]

    %% Post-activation
    M --> N[Audit & security logging]
    N --> O["Trigger welcome flow<br/>(welcome email, onboarding checklist, tips)"]
    O --> P([End])

    %% Styling hints (optional)
    classDef action fill:#eef,stroke:#447,stroke-width:1px;
    classDef decision fill:#ffe,stroke:#aa7,stroke-width:1px;
    class B,C,E,H,I,J,K,K2,M,N,O action
    class D,F,G,L decision

```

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