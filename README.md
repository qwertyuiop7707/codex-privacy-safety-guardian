# Codex Privacy Safety Guardian

A personal privacy, safety, and skill-governance framework for Codex and other AI coding agents.

A project-local, instruction-only governance skill for Codex and AI agents. It must not be installed globally by default, and installation requires the user to manually specify the target project.

A personal privacy and safety governance skill that makes AI agents ask before exposing, sharing, installing, downloading, deleting, overwriting, or reusing sensitive data.

This is an instruction-only, project-local-by-default AI agent skill. It helps an agent review privacy risk, confirm the target project before installation, redact personal data, check sensitive outputs, inspect third-party skills, review downloads, maintain audit logs, inventory installed skills, and pause before destructive or high-risk commands.

It does not automatically read, upload, transmit, delete, install, scan, monitor, or execute anything. It provides governance rules for the agent to follow.

Core principle:

```text
Redact before analysis. Check before output. Scan before install.
Confirm before risk. Log sensitive process.
```

Data may be read, analysed, or retained only for the current user and current working context by default. Publishing, uploading, sharing, exporting, cross-project reuse, or external communication requires fresh single-use manual confirmation.

This skill must not be installed globally by default. Before installing it, the agent must ask the user to manually specify the target project, repository, workspace, or working directory.

## Why This Exists

AI coding agents can read local files, inspect repositories, process transcripts, modify code, install skills, download repositories, run shell commands, and produce public-facing text. Those workflows can expose:

- personal data and third-party private data;
- API keys, tokens, passwords, private keys, and `.env` files;
- private project paths, logs, screenshots, and transcripts;
- skill supply-chain risks, prompt injection, and data exfiltration;
- destructive shell commands, accidental overwrites, and force pushes;
- accidental publication, upload, external sharing, or cross-project reuse of private data;
- unclear data retention or missing process records.

This skill gives the agent a structured operating framework for those moments.

## Target Users

Use this repository if you regularly ask Codex, Claude Code, Cursor, Gemini CLI, GitHub Copilot, or another AI agent to:

- install a privacy or safety skill into a specific project, repository, workspace, or working directory;
- analyze local files, datasets, transcripts, emails, logs, or archives;
- process material that may contain names, addresses, emails, phone numbers, IDs, financial data, medical data, precise locations, API keys, tokens, passwords, or private keys;
- install, update, inspect, or remove third-party AI agent skills;
- download repositories, packages, scripts, models, datasets, examples, or archives;
- modify GitHub repositories, workflows, deployment config, cron jobs, or secrets;
- run shell commands that may delete, overwrite, move, reset, push, install, or expose data;
- publish, upload, export, share, repost, reuse, or transfer project content across contexts;
- create public-facing reports, README files, documentation, GitHub issues, pull requests, or emails.

## Core Modules

0. **Project-Local Scope Restriction**  
   Treats this skill as project-local by default and prevents global installation or cross-project application unless the user explicitly requests and confirms it.

0.1 **Project Selection Confirmation Before Installation**  
   Requires the user to manually specify the target project, repository, workspace, or working directory before installation, enabling, copying, linking, or activation.

1. **Project Privacy Risk Check**  
   Performs a lightweight DPIA-style review before the agent handles a project, file, dataset, repository, or automation workflow.

2. **Input-Side PII Redaction**  
   Scans likely sensitive content and uses stable placeholders before deeper analysis.

3. **Output Privacy Confirmation Gate**  
   Checks whether output may reveal private information, then asks for fresh single-use confirmation before showing it.

4. **Skill Installation Safety Gate**  
   Reviews third-party skills by inspecting `SKILL.md`, scripts, hooks, assets, references, install files, network behavior, credential access, and suspicious instructions.

5. **Third-Party Data Download Check**  
   Reviews downloads for embedded private data, credentials, logs, transcripts, and risky execution paths.

6. **Data Retention and Process Audit Log**  
   Records files read, files modified, commands executed, scans performed, confirmations requested, and retention decisions.

7. **Skill Inventory and Overlap Review**  
   Maintains an inventory after skill installation, update, or removal, including overlap and risk review.

8. **Dangerous Command and Destructive Action Gate**  
   Requires fresh single-use confirmation before deleting, overwriting, force pushing, running untrusted scripts, modifying secrets, or changing global configuration.

9. **External Sharing / Reuse Confirmation Gate**  
   Requires fresh single-use confirmation before publishing, uploading, sharing, exporting, reposting, transferring, reusing in another project, or using conversations, files, logs, summaries, or derived materials for external communication.

## Project Selection Required Before Installation

This skill is project-local by default and must not be installed globally unless the user explicitly requests and confirms a global installation.

Before installing this skill, the agent must ask the user to manually specify the target project, repository, workspace, or working directory where the skill should be installed.

The agent must not infer, guess, or reuse a previous project as the installation target without fresh single-use confirmation.

If no target project is provided, the agent must not install the skill.

The installation confirmation should include:

- target project name;
- target project path or repository URL;
- whether the installation is project-local or global;
- whether the skill will affect only this project;
- whether any existing skills in that project may overlap;
- whether the user confirms this single installation action.

Recommended confirmation prompt:

```text
This skill is project-local by default.
Please specify the target project, repository, workspace, or working directory where you want to install it.
I will not install it globally or apply it to other projects unless you explicitly confirm that.
```

## External Sharing / Reuse Confirmation

This skill treats all conversations, files, project data, transcripts, logs, analysis results, and derived summaries as private by default.

By default, such data should remain only within the user's own account, local project, or current agent working context.

The agent must not publish, upload, share, export, repost, transfer, reuse in another project, include in public documentation, send to another person, or use the content for external communication unless the user gives fresh single-use manual confirmation.

This rule applies even if the user previously gave permission for the agent to read, analyse, summarise, or retain the data.

Reading or analysing data is not the same as permission to share, publish, upload, reuse, or repurpose it.

## Default Safety Rule

Previous permission never creates permanent permission.

The agent should ask again before:

- installing, enabling, copying, linking, or activating this skill in any project;
- reading unredacted sensitive files;
- outputting private data;
- installing, updating, or removing skills;
- downloading third-party repositories or archives;
- running external scripts;
- deleting or overwriting files;
- executing dangerous shell commands;
- modifying secrets, credentials, workflows, cron jobs, or global configuration;
- publishing, uploading, sharing, exporting, committing, pushing, reusing, or externally communicating sensitive or private data.

All confirmations are single-use only.

## Repository Structure

```text
codex-privacy-safety-guardian/
├── README.md
├── LICENSE
├── AGENTS.md
├── SKILL.md
├── references/
│   ├── DPIA_CHECKLIST.md
│   ├── GDPR_CCPA_PRIVACY_PRINCIPLES.md
│   ├── PII_REDACTION_RULES.md
│   ├── SKILL_INSTALLATION_RISK_CHECKLIST.md
│   ├── DANGEROUS_COMMAND_POLICY.md
│   └── DATA_RETENTION_POLICY.md
├── templates/
│   ├── PRIVACY_AUDIT_LOG_TEMPLATE.md
│   ├── SKILL_INVENTORY_TEMPLATE.md
│   ├── INSTALLATION_REVIEW_TEMPLATE.md
│   ├── OUTPUT_PRIVACY_CONFIRMATION_TEMPLATE.md
│   └── DANGEROUS_COMMAND_CONFIRMATION_TEMPLATE.md
├── examples/
│   ├── example-redacted-input.md
│   ├── example-skill-installation-review.md
│   ├── example-dangerous-command-warning.md
│   └── example-skill-inventory.md
├── agents/
│   └── openai.yaml
└── scripts/
    └── optional-placeholder.md
```

## Installation Intent

This repository starts as an instruction-only skill. It does not include active scripts that scan files, transmit data, install dependencies, or intercept commands.

This is a behavior-specification skill, not a background monitoring tool. It does not run by itself, watch your filesystem, upload data, delete files, install skills, or execute shell commands.

The Project Selection Confirmation Gate is an instruction rule for agents. It requires the agent to ask for a target project before installation, but it cannot physically prevent a user from manually copying the folder into a global skills directory outside the agent workflow.

For Codex-style skill installation, copy or install the `codex-privacy-safety-guardian` folder into the agent's skills directory according to your local agent setup. Prefer project-local installation if the skill should apply only to one workspace. Do not install globally unless the user explicitly requests and confirms global scope.

## Scanner Integrations

When reviewing third-party skills, use available external scanners where appropriate:

- Cisco AI Defense Skill Scanner: https://github.com/cisco-ai-defense/skill-scanner
- Snyk Agent Scan: https://github.com/snyk/agent-scan
- SkillFortify: https://github.com/varun369/skillfortify

Do not install or run external scanners automatically. Confirm the scanner source, command, files scanned, and any network behavior first.

## Important Limits

This skill is not legal advice, a compliance certification, a data-loss-prevention product, or a guarantee that an AI provider will not process data. It is a structured workflow that helps an agent minimize unnecessary exposure, request confirmation before risky actions, and keep better process records.

## Search Keywords

Codex skill, AI agent skill, privacy skill, AI safety skill, project-local skill, project selection confirmation, installation confirmation, PII redaction, data protection, DPIA, GDPR, CCPA, skill scanner, agent skill security, prompt injection, data exfiltration, dangerous command guard, destructive shell command confirmation, skill inventory, data retention, privacy audit log, input anonymization, output privacy check, external sharing confirmation, cross-project reuse, personal privacy for AI agents.

## Suggested GitHub Metadata

Description:

```text
A Codex and AI agent skill for project-local installation confirmation, privacy risk checks, PII redaction, output confirmation, external sharing confirmation, skill installation review, audit logging, skill inventory, and dangerous command protection.
```

Topics:

```text
codex, codex-skill, ai-agent, ai-agent-skill, privacy, ai-safety,
project-local, project-selection, installation-confirmation,
pii-redaction, data-protection, gdpr, ccpa, dpia, skill-security,
prompt-injection, data-retention, external-sharing, cross-project-reuse,
dangerous-command, shell-safety
```
