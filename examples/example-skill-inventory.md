# Example Skill Inventory

Updated: 2026-06-07

Scope: project-local

## Installed Skills

| Skill | Source | Scope | Version/commit | Main function | Privacy risk | Security risk | Overlap | Last used | Usage count | Recommendation |
|---|---|---|---|---|---|---|---|---|---:|---|
| codex-privacy-safety-guardian | local repo | project-local | `[COMMIT_HASH]` | Privacy, skill install review, audit logs, dangerous action gate | Medium | Low | none | unknown | 0 | keep |
| example-redactor | example source | project-local | `[COMMIT_HASH]` | PII redaction | Medium | Medium | overlaps with guardian redaction guidance | unknown | 0 | review |

## Overlap Review

- `example-redactor` overlaps with the input redaction module.
- Keep both only if `example-redactor` provides deterministic local scanning.
- Prefer project-local scope until the user confirms global use.
