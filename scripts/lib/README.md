# scripts/lib/

Shared Python utilities used by the framework. **Python 3.12+ stdlib only — no pip dependencies.**

## Expected contents

| Module | Purpose |
|---|---|
| `ssh.py` | SSH helper — connects to servers in `inventory/hosts.toml`, runs commands, captures output for dual-logging |
| `inventory.py` | Parse `inventory/hosts.toml`, expand groups, iterate servers |
| `audit.py` | Format dual-log entries, append to `servers/<host>/log.md`, sync to remote `~/admin_audit.md` |
| `format.py` | Consistent output formatting for `/server-status`, `/fleet-status` commands |

## Design principles

- **stdlib only** — no `paramiko`, no `toml` library (use `tomllib` from 3.11+), no `rich` (plain text is fine)
- **No state** — every function takes inventory + target as parameters; no module-level config
- **Fail loud** — raise explicit exceptions; never swallow errors silently
- **Logged every time** — every function that touches a server calls `audit.log_action()` as its final step

Utilities will be added in future commits, extracted from the production reference implementation.
