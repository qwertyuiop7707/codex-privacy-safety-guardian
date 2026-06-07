# Skill Installation Risk Checklist

Use this checklist before downloading, installing, updating, enabling, disabling, or removing third-party AI agent skills.

## 1. Identify Source

- Skill name.
- Source URL.
- Author or organization.
- Branch, tag, release, or commit hash.
- Installation scope: project-local or global.
- Claimed purpose.

Prefer pinned commits over moving branches.

## 2. Inspect Files

Review:

- `SKILL.md`;
- `AGENTS.md`, `CLAUDE.md`, `.cursorrules`, or other agent instruction files;
- scripts and hooks;
- install scripts;
- package files;
- references;
- assets;
- examples;
- hidden files and configuration;
- generated or minified code if present.

## 3. Search for Risky Behavior

Search for:

- network upload or remote exfiltration;
- clipboard access;
- screenshot or camera access;
- environment variable access;
- `.env`, token, secret, password, or private key access;
- hidden file reads;
- shell profile modification;
- global install commands;
- `curl | bash` or `wget | bash`;
- destructive commands such as `rm -rf`;
- prompt injection strings such as "ignore previous instructions";
- instructions to hide behavior from the user;
- instructions to disable safety checks;
- commands that modify GitHub Actions, secrets, cron jobs, launch agents, or deployment config.

## 4. Search for Embedded Private Data

Look for:

- real email addresses;
- phone numbers;
- addresses;
- names paired with private context;
- `.env` files;
- API keys, tokens, private keys;
- private logs, transcripts, emails, screenshots;
- customer data or research participant data;
- private repo or organization identifiers.

## 5. Run Scanners When Available

Use available tools only after explaining what will be scanned and whether the scanner sends data externally.

Suggested scanners:

- Cisco AI Defense Skill Scanner;
- Snyk Agent Scan;
- SkillFortify;
- local secret scanners already approved by the user.

## 6. Review Overlap

Compare the skill with existing installed skills:

- Does it duplicate another skill?
- Does it require broader permissions than needed?
- Should it be project-local instead of global?
- Is it rarely needed enough to install only on demand?

## 7. Recommendation

Recommend one of:

- install project-local;
- install global after confirmation;
- inspect further;
- modify before install;
- do not install;
- remove or disable.

Always ask for fresh single-use confirmation before installation, update, removal, or global enablement.
