# Example Dangerous Command Warning

The requested action is high risk and needs fresh single-use confirmation.

## Proposed Action

Exact command:

```bash
rm -rf work/tmp-analysis
```

## Purpose

Remove temporary analysis files after a completed task.

## Affected Scope

- Files/folders: `work/tmp-analysis`
- Branches/remotes: none
- Services/accounts: none
- Configuration/secrets: unknown until directory contents are listed

## Risks

- Privacy risk: the directory may contain raw sensitive data or placeholder mappings.
- Security risk: low if contents are temporary, unknown without listing first.
- Destructive effect: files would be permanently removed from this workspace.
- External transmission risk: none.

## Safer Alternatives

- List files first.
- Move the directory to a quarantine folder before deletion.
- Delete only redacted generated files.

Fresh single-use confirmation is required before running the command.
