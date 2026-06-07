# Example Skill Installation Review

Skill: example-privacy-helper

Source: `https://github.com/example/example-privacy-helper`

Version/branch/commit: `main` at `[COMMIT_HASH]`

Requested scope: project-local

## Purpose

The skill claims to help redact personal data before document analysis.

## Files Reviewed

- `SKILL.md`: reviewed
- Scripts: `scripts/redact.py` reviewed
- Hooks: none found
- Assets: none found
- References: reviewed
- Install/package files: none found

## Risk Findings

- Network behavior: none found in reviewed files
- Clipboard/screenshot access: none found
- Environment or `.env` access: none found
- Credential handling: none found
- Shell profile/global config changes: none found
- Dangerous commands: none found
- Prompt injection patterns: none found
- Embedded personal or private data: sample email replaced with placeholder
- Third-party data: none found

## Scanner Results

- Scanner used: not available locally
- Data sent externally: no
- Result: manual review only

## Recommendation

Recommended action: install project-local after confirmation.

Reason: privacy purpose is aligned, no obvious risky behavior was found, and project-local scope limits exposure.
