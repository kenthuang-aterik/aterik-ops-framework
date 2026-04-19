# .claude/commands/

Claude Code slash command definitions for this framework.

When you run `/server-status web-01` in a Claude Code session inside this repository, Claude reads the matching command definition here and executes its instructions.

## Expected commands

| Command | Purpose |
|---|---|
| `/server-status <host>` | Full health check of a single server: disk, memory, services, recent log entries |
| `/fleet-status` | One-line status for every server in `inventory/hosts.toml` |
| `/security-audit <host>` | Security review: open ports, package patch level, auth logs, firewall state |
| `/session-end` | Wrap up a session: commit pending changes, push, update session log |

## Command file format

```markdown
# /command-name

<One-line description>

## Usage
`/command-name <arg>`

## Instructions
<Detailed steps Claude follows when the command is invoked>

## Required dual-log entries
<What must be logged to `servers/<host>/log.md` and `~/admin_audit.md`>
```

## Adapting for non-Claude agents

See `../../AGENTS.md` for guidance on translating these slash commands to:
- Shell scripts or Makefile targets (for OpenAI Codex CLI)
- Cursor native commands
- Aider `/run` targets
- Generic agent tool calls

The command definitions themselves will be added in future commits, extracted from the production reference implementation.
