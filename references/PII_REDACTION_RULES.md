# PII Redaction Rules

Use this guide when user-provided, local, or downloaded content may include personal data, sensitive data, credentials, or third-party private data.

## Redaction Categories

| Category | Placeholder |
|---|---|
| Person name | `[PERSON_1]` |
| Email address | `[EMAIL_1]` |
| Phone number | `[PHONE_1]` |
| Address | `[ADDRESS_1]` |
| Precise location | `[LOCATION_1]` |
| Token | `[TOKEN_1]` |
| API key | `[API_KEY_1]` |
| Password | `[PASSWORD_1]` |
| Bank or payment data | `[BANK_1]` |
| Medical or health data | `[MEDICAL_1]` |
| Private key | `[PRIVATE_KEY_1]` |
| Authentication cookie | `[AUTH_COOKIE_1]` |
| ID number | `[ID_NUMBER_1]` |
| Private project information | `[PRIVATE_PROJECT_1]` |
| Other private data | `[PRIVATE_DATA_1]` |

Increment placeholders consistently within the same task:

```text
[PERSON_1], [PERSON_2], [EMAIL_1], [EMAIL_2]
```

## Handling Rules

- Keep placeholder mappings private.
- Do not include raw sensitive values in logs, warnings, examples, generated reports, or public output.
- Prefer redacted working copies for analysis.
- If exact values are needed to complete the task, ask for fresh single-use confirmation before using or revealing them.
- Avoid storing raw sensitive data in persistent artifacts.
- When unsure whether text is sensitive, treat it as sensitive until clarified.

## Common Patterns to Check

- emails and usernames;
- phone numbers;
- full names paired with contact information;
- addresses and precise locations;
- government or school IDs;
- financial accounts, cards, invoices, tax IDs;
- medical conditions, prescriptions, appointments, insurance IDs;
- secrets, tokens, API keys, passwords, private keys, auth cookies;
- `.env`, `.npmrc`, `.pypirc`, SSH config, cloud credentials;
- private logs, private emails, private transcripts, customer records;
- screenshots or OCR text containing private data.

## Redacted Output Example

```text
Original category: email address
Redacted output: [EMAIL_1]

Original category: API key
Redacted output: [API_KEY_1]
```

Do not print the original values unless the user gives fresh confirmation for that exact disclosure.
