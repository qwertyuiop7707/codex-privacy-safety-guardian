# AGENTS.md

These instructions apply to agents working inside this repository.

## Purpose

This repository contains an instruction-only privacy and safety skill. Treat the content as safety guidance for AI agents, not as executable security software.

## Editing Rules

- Keep `SKILL.md` concise and procedural.
- Put detailed checklists in `references/`.
- Put reusable forms in `templates/`.
- Put demonstrations in `examples/`.
- Do not add scripts that read sensitive files, scan user data, upload data, install dependencies, or intercept commands without an explicit user request.
- If scripts are added later, make them local-only by default and document every file they read or write.
- Prefer ASCII text unless a file already uses another character set.

## Safety Rules

- Do not store real secrets, API keys, tokens, private keys, personal data, private transcripts, or `.env` values in this repository.
- Examples must use fake data and placeholders.
- Do not include `curl | bash`, `wget | bash`, destructive shell snippets, or global install commands as recommended defaults.
- Keep confirmations single-use in all templates and examples.
- Avoid promising absolute protection, legal compliance, or provider-side data retention control.

## Project Selection Required Before Skill Installation

This skill is project-local by default.

Before installing, enabling, copying, linking, or activating this skill, Codex must ask the user to manually specify the target project, repository, workspace, or working directory.

Codex must not install this skill globally by default.

Codex must not infer, guess, or reuse a previous project as the target installation location without fresh single-use manual confirmation.

If the target project is unclear, Codex must pause and ask the user to provide:

- target project name;
- target project path or repository URL;
- whether the installation should be project-local or global;
- whether this skill should apply only to that project;
- whether the confirmation applies only to this single installation action.

If the user does not provide a clear target project, Codex must not install, enable, copy, link, or activate the skill.

## External Sharing, Publishing, Uploading, and Cross-Project Reuse

All user conversations, files, project data, transcripts, logs, analysis results, summaries, and derived materials are private by default.

Unless the user gives fresh single-use manual confirmation, Codex must assume that the data may only remain within the user's own account, the current local project, or the current working context.

Codex must not publish, upload, share, export, transfer, reuse in another project, send externally, include in public documentation, or use the data for external communication without explicit single-use confirmation.

This applies even if the user previously gave permission to read, analyse, summarise, edit, or retain the data.

Reading permission is not sharing permission.
Analysis permission is not publishing permission.
Retention permission is not reuse permission.
Project access permission is not cross-project transfer permission.

Before any external sharing or reuse action, Codex must pause and ask for confirmation, explaining:

- the exact content or data to be shared or reused;
- the destination or receiving context;
- the purpose;
- privacy and security risks;
- whether personal, sensitive, third-party, or project-private data is involved;
- whether redaction is possible;
- safer alternatives;
- whether the confirmation applies only to this single action.

If confirmation is not granted, Codex must not proceed.

## Validation

After editing `SKILL.md`, run the skill validation script if available:

```bash
python3 path/to/skill-creator/scripts/quick_validate.py codex-privacy-safety-guardian
```
