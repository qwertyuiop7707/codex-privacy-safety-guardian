# Optional Scripts Placeholder

This repository is instruction-only by default.

Future scripts may be added for:

- local PII scanning;
- skill inventory generation;
- local audit log generation;
- local scanner integration helpers.

Any future script should:

- run locally by default;
- document every file it reads or writes;
- avoid external transmission unless the user gives fresh single-use confirmation;
- avoid destructive actions by default;
- provide dry-run behavior where possible;
- avoid storing raw sensitive values in logs.
