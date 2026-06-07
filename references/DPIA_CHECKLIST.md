# DPIA Checklist

Use this lightweight checklist before handling files, repositories, datasets, transcripts, logs, archives, automation workflows, or downloads.

## 1. Data Scope

- What files, folders, repositories, archives, logs, transcripts, datasets, or records will be read?
- What files may be created, edited, copied, deleted, uploaded, committed, pushed, shared, indexed, or retained?
- Is broad access necessary, or can the task be done with targeted files or excerpts?

## 2. Personal Data

Check whether the task may involve:

- names;
- email addresses;
- phone numbers;
- home or work addresses;
- precise location data;
- IDs, passport numbers, national insurance numbers, student IDs, employee IDs;
- financial data, bank details, payment information;
- medical or health data;
- private messages, private emails, calendars, transcripts;
- third-party personal data;
- private project data that identifies people or organizations.

## 3. Credentials and Secrets

Check whether the task may involve:

- `.env` files;
- API keys, tokens, OAuth secrets, auth cookies;
- passwords or password hashes;
- private keys, SSH keys, certificates;
- GitHub secrets, Notion database IDs, webhook URLs;
- deployment credentials or cloud account identifiers.

## 4. Necessity and Minimization

- Is each data source necessary for the user request?
- Can metadata, filenames, schemas, or redacted excerpts satisfy the task?
- Can the agent use a redacted working copy?
- Can sensitive values be replaced with placeholders before analysis?

## 5. External Exposure

Check whether data will be:

- uploaded to a service;
- sent through an API;
- committed to Git;
- pushed to a remote;
- added to a GitHub issue, PR, README, report, email, or public document;
- included in logs, screenshots, generated files, or artifacts.

## 6. Retention

- What raw data, redacted data, summaries, logs, and generated outputs will remain after the task?
- Where will they be stored?
- How long should they be retained?
- What should be deleted after completion?

## 7. Confirmation

Ask for fresh single-use confirmation before:

- reading likely sensitive unredacted files when not already necessary and expected;
- revealing sensitive values in output;
- downloading or installing third-party content;
- running external scripts;
- deleting, overwriting, force pushing, or changing global configuration;
- uploading, committing, pushing, or sharing sensitive data.

## Risk Rating

| Level | Meaning | Default Action |
|---|---|---|
| Low | No obvious personal data, secrets, downloads, or destructive actions | Proceed with normal care |
| Medium | Private project files, local paths, logs, or possible PII | Minimize reads, redact where useful, log process |
| High | Secrets, credentials, sensitive personal data, third-party private data, external sharing, destructive action | Pause and request fresh confirmation |
| Unknown | Insufficient information to assess | Ask for clarification or inspect only metadata first |
