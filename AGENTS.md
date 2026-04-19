# Using This Framework with Non-Claude Agents

This framework was built for [Claude Code](https://github.com/anthropics/claude-code), but the governance patterns — role separation, dual-log audit, ISO-aligned discipline — apply to any agentic coding tool.

## What's Claude-specific vs. what's universal

| Component | Claude-specific? | How to adapt |
|---|---|---|
| `CLAUDE.md` governance rules | Yes (Claude reads this file) | Rename or copy to your agent's config format (e.g., `.cursorrules`, `codex-instructions.md`, `.aider/conventions.md`) |
| `.claude/commands/` slash commands | Yes (Claude Code skill format) | Rewrite as shell scripts, Makefile targets, or your agent's native command format |
| 3-role separation (PM / IT Admin / Auditor) | **No** — pure pattern | Run 3 sessions of any agent in separate directories |
| Dual-log audit discipline | **No** — pure pattern | Implement as a shell wrapper or pre-commit hook (already provided) |
| Pre-commit hook (blocks un-logged changes) | **No** — standard git hook | Works with any agent that commits via git |
| `kb/` skills with review states | **No** — markdown files | Any agent can read markdown |
| `inventory/hosts.toml` + `servers/<host>/` | **No** — file convention | Any agent can parse TOML + read/write markdown |
| CAPA, incidents, xtasks | **No** — markdown files | Universal |

**Bottom line:** ~80% of this framework is agent-agnostic. The 20% that's Claude-specific is the prompt engineering (`CLAUDE.md`) and the slash command format (`.claude/commands/`).

## Quick adaptation guides

### OpenAI Codex CLI
1. Copy `CLAUDE.md` content to `codex-instructions.md` (or use Codex's `--instructions` flag)
2. Slash commands → shell scripts in `scripts/commands/`
3. Everything else works as-is

### Cursor Agent
1. Copy `CLAUDE.md` content to `.cursorrules`
2. Slash commands → Cursor's native command format or Makefile targets
3. Everything else works as-is

### Aider
1. Copy `CLAUDE.md` content to `.aider/conventions.md`
2. Slash commands → `/run` targets in `.aider/` config
3. Everything else works as-is

### Generic LLM agent (LangChain, CrewAI, AutoGen, etc.)
1. Parse `CLAUDE.md` as the system prompt for your IT Admin agent
2. Create separate agent instances for PM, IT Admin, Auditor roles
3. Implement dual-log as a tool/function the agent calls after every SSH command
4. Use the pre-commit hook unchanged

## Contributing agent-specific adaptations

If you adapt this framework for a specific agent tool and want to contribute the guide, PRs are welcome. Include:
- Which agent tool and version
- What you changed and why
- A working example of the dual-log pattern in that agent's format
