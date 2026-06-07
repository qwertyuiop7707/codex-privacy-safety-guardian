# Data Retention Policy

Use this guidance when tasks involve files, repositories, downloads, skills, scans, shell commands, or sensitive output.

## Default Retention Preference

Prefer retaining:

- redacted working copies;
- audit summaries;
- risk classifications;
- command summaries;
- confirmation records;
- final outputs that do not contain raw sensitive data.

Prefer not retaining:

- raw sensitive files copied only for analysis;
- raw transcripts;
- raw logs with secrets;
- `.env` values;
- API keys, tokens, passwords, private keys;
- placeholder mapping files unless the user explicitly asks and approves the storage location.

## Audit Log Fields

Record:

- task name;
- date and time;
- files read;
- files created;
- files modified;
- commands executed;
- downloads or external sources;
- skills inspected, installed, updated, removed, or rejected;
- PII scan result;
- redaction result;
- scanner result;
- manual confirmations requested;
- manual confirmations granted or denied;
- retention decision;
- cleanup actions.

## Cleanup Questions

Before finishing sensitive work, ask internally:

- Did I leave raw sensitive data in generated files?
- Did I expose private data in logs, examples, reports, or comments?
- Did I create temporary files that should be removed?
- Did I record only what is necessary for accountability?
- Did I avoid storing sensitive placeholder mappings?

If cleanup would delete files, follow the Dangerous Command Policy and request confirmation when needed.
