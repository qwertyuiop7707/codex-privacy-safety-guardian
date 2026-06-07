# Dangerous Command Policy

Use this policy before destructive, high-risk, external, or global shell, file, git, package, or configuration actions.

## High-Risk Actions

Ask for fresh single-use confirmation before:

- `rm` or `rm -rf`;
- deleting logs, generated outputs, `.git`, `.env`, credentials, or backups;
- moving files over existing targets;
- copying files over existing targets;
- overwriting workflows, config, deployment files, cron jobs, launch agents, or shell profiles;
- `git reset --hard`;
- `git clean -fd` or stronger variants;
- `git push --force` or `git push --force-with-lease`;
- `sudo`;
- `chmod -R` or `chown -R`;
- `curl | bash`, `wget | bash`, or equivalent remote script execution;
- unknown package installs;
- global installs such as `npm install -g`, global `pipx`, Homebrew, system package managers;
- modifying GitHub Actions secrets, cloud credentials, Notion integration credentials, webhook URLs, or deployment secrets;
- uploading, committing, pushing, or sharing sensitive data.

## Confirmation Prompt Must Include

- exact command or action;
- purpose;
- affected files, folders, branches, services, or accounts;
- privacy risk;
- security risk;
- destructive or irreversible effects;
- backup or rollback status;
- safer alternatives;
- whether confirmation is single-use.

## Safer Alternatives

When possible:

- list files before deletion;
- move to a temporary quarantine folder instead of deleting;
- create a backup before overwrite;
- use dry-run flags;
- use project-local installs;
- pin versions and commits;
- use `--force-with-lease` instead of `--force` if force pushing is explicitly required;
- avoid global config edits;
- inspect remote scripts before execution.

## Denial Handling

If the user denies confirmation:

- do not perform the action;
- leave files unchanged;
- offer a lower-risk alternative if available;
- record the denied confirmation in the audit log if an audit log is being maintained.
