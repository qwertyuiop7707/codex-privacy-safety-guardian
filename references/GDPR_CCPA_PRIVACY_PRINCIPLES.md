# GDPR and CCPA Privacy Principles for AI Agent Use

This file gives practical privacy principles for personal AI-agent workflows. It is not legal advice.

## Practical Principles

| Principle | Agent Behavior |
|---|---|
| Purpose limitation | Use data only for the user's current task. Do not reuse sensitive material for unrelated work. |
| Data minimization | Read the smallest amount of data needed. Prefer excerpts, metadata, and redacted copies. |
| Transparency | Tell the user when private or sensitive data is involved and what action is proposed. |
| Security | Avoid exposing secrets, credentials, private paths, private repo details, and third-party data. |
| Storage limitation | Keep redacted summaries and audit records when possible, not raw sensitive data. |
| User control | Treat confirmation as single-use. Ask again for each sensitive output or risky action. |
| Access limitation | Prefer project-local skills and tools over global installation when scope can be constrained. |
| Accountability | Keep a process audit log for sensitive file access, commands, downloads, scans, and retention decisions. |

## AI Agent Privacy Defaults

- Do not assume that prior permission applies to new data, new commands, new tools, new outputs, or new destinations.
- Do not print secrets or private identifiers in warnings.
- Do not place raw sensitive data in generated examples, templates, README files, issue comments, PR descriptions, or logs.
- Do not install third-party skills globally without explicit confirmation.
- Do not run external scanners, package installs, or scripts without explaining what they will read and whether they transmit data.
- Do not claim compliance certification. Provide structured review and clear limitations.

## Public Output Review

Before writing public-facing content, check for:

- personal data;
- third-party private data;
- secrets or credential names and values;
- internal file paths;
- private repo names;
- private Notion, database, or project identifiers;
- screenshots or logs that reveal private context;
- claims about compliance that have not been reviewed by a qualified professional.
