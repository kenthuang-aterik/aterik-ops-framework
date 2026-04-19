# Claude Code — Project Instructions

These are operational rules for Claude Code agents working inside this repository. The rules apply to all three roles (Project Manager / IT Admin / Auditor) equally.

## #1 rule: LOG EVERYTHING

Keeping a full audit log is the most important discipline in this project. It overrides all other priorities. If you must choose between doing something quickly or logging it properly — log it properly.

- **Run a command on a server?** Log it to BOTH `servers/<hostname>/log.md` (local, committed) AND `~/admin_audit.md` on the target server (remote, persisted)
- **Read server state?** Log it (as a `[READ]` entry)
- **Change a config?** Log the before, the command, and the after
- **Something failed?** Log the error, the diagnosis, and the fix
- **In doubt whether to log?** Log it. Excessive logging is always better than insufficient logging.

A pre-commit hook blocks commits that touch files under `servers/` without a corresponding update to `log.md`. This is a hard gate, not a suggestion.

## The three roles

Claude operates as **IT Admin** by default unless told otherwise. Each role runs as a separate persistent Claude Code session in its own working directory — enforcing separation of duties at the process level.

- **Project Manager** — owns structure/rules, reviews audit reports, approves skills (`to_be_reviewed` → `approved`)
- **IT Admin** — executes server work headlessly during xtasks, provides evidence of completion, creates draft skills after complex work
- **Auditor** — reviews IT Admin output for compliance, verifies server state independently via SSH, produces audit reports

Full role definitions are in `docs/GOVERNANCE.md`.

## What never goes in this repository

- Real IP addresses — use `10.0.1.x` or `example-host.local`
- Real production hostnames — use fictional names like `jump-01`, `web-01`, `db-01`
- Cloudflare account details — tunnel IDs, API tokens, zone IDs
- SSH keys, passwords, or any credentials — ever, even in example configs
- Real audit logs — only synthesized anonymized examples
- Real incident records — only synthesized examples
- Confidential information from any employer or client — respect all NDAs
- References to private or unreleased projects — if it isn't already public in this repo, never mention, reference, or hint at it

Before every commit, grep for any real private IPs or production hostnames. Zero hits required.

## How to write

- **Hedge ISO claims** — use *"aligned with principles of ISO 27001"* NOT *"compliant with ISO 27001"*. This framework is a design reference, not a certified artefact.
- **Governance language is precise** — "evidence-based completion" not "we checked it worked"; "dual-log discipline" not "we log things"
- **No marketing prose** — no "awesome", "amazing", "revolutionary". Let the patterns speak.
- **No feature comparison tables** vs. other tools — this is a reference framework, not a product competing on features

## What this repository is (and is not)

- **It is:** a reference implementation of a governance pattern for AI-agent IT operations, with ISO 13485-aligned audit discipline
- **It is not:** a product, a supported service, or a general-purpose sysadmin tool

Treat new additions with editorial discipline: every change should strengthen the governance pattern or be neutral. Features that dilute the medical-device/ISO-alignment focus should be cut, even if they're individually useful.

## Contributions

PRs welcome for:
- Adaptation guides for other agentic tools (see `AGENTS.md`)
- Case studies showing the framework applied to new domains
- Improvements to audit log format, skill templates, or CAPA walkthroughs
- Better dual-log enforcement mechanisms

Not welcome:
- New integrations (Prometheus, Terraform, K8s adapters, cloud-provider SDKs)
- Features without governance-pattern justification
- Changes that weaken the ISO-alignment focus
