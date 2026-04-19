# Server Ops the way Medical-Device Teams Do It

A Claude Code governance framework with ISO 13485-aligned audit discipline, separation of duties, and pre-commit log gates.

---

Most AI-agent frameworks optimize for speed. This one optimizes for **auditability**. It applies the same governance discipline that medical-device teams use under ISO 13485 — dual-log audit trails, formal role separation, evidence-based change control, corrective-action tracking — to the problem of running production Linux infrastructure through AI agents.

This framework has been operating continuously across a production hybrid cloud fleet since September 2025. This repository contains the sanitized reference implementation; production instance details and logs are not disclosed.

## Why this exists

AI agents are increasingly capable of running infrastructure. But "capable" and "governed" are different things. When an AI agent reboots a server, installs a package, or changes a firewall rule:

- **Who approved it?** (Separation of duties)
- **What was the state before and after?** (Dual-log audit trail)
- **Can we prove the change was verified?** (Evidence-based completion)
- **If something went wrong, is there a corrective-action record?** (CAPA)

Regulated industries — medical devices, pharma, defense — have answered these questions for decades. This framework applies their answers to AI-agent operations.

## Three-role governance

```mermaid
graph LR
    PM[Project Manager] -->|approves skills, reviews audits| Admin[IT Admin Agent]
    Admin -->|executes tasks, logs everything| Servers[(Fleet)]
    Auditor[Auditor Agent] -->|reviews IT Admin work via SSH| Servers
    Auditor -->|submits audit reports| PM
    PM -->|improves framework based on audits| Admin
```

| Role | Responsibilities | Operates as |
|---|---|---|
| **Project Manager** | Owns project structure, reviews audit reports, approves skills (formal state: `to_be_reviewed` → `approved`), maintains CLAUDE.md rules | Dedicated Claude Code session |
| **IT Admin** (default) | Executes server work via SSH, logs every action to dual-log, creates xtask branches, provides evidence of completion, writes draft skills | Headless autonomous agent during xtask execution |
| **Auditor** | Reviews IT Admin work for compliance, verifies server state independently via SSH, produces audit reports | Dedicated Claude Code session |

Each role runs as a **separate persistent Claude Code session** in its own working directory — enforcing separation of duties at the process level, not just the prompt level.

## The #1 rule: LOG EVERYTHING

Every operation is logged to **two places simultaneously**:

1. **Local project log** — `servers/<hostname>/log.md` (committed to git)
2. **Remote server audit log** — `~/admin_audit.md` on the target server itself

A pre-commit hook blocks any commit that touches server files without a corresponding log update. This is a **hard gate, not a suggestion**.

```
# Example dual-log entry (anonymized)
[2025-11-15 14:32:07 UTC] [IT Admin] [web-01]
ACTION: apt upgrade openssl (CVE-2025-XXXXX patch)
BEFORE: openssl 3.0.13
COMMAND: sudo apt-get update && sudo apt-get install -y openssl
AFTER: openssl 3.0.15
VERIFIED: openssl version → 3.0.15 ✓
LOGGED TO: servers/web-01/log.md + web-01:~/admin_audit.md
```

## ISO alignment

This framework is **aligned with the principles of** the following standards (not certified — alignment is a design goal, not a compliance claim):

| Standard | Scope | How this framework addresses it |
|---|---|---|
| **ISO/IEC 27001** | Information security management | Dual-log audit trail, access control via role separation, incident registry, change management via xtasks |
| **ISO/IEC 27799** | Health informatics security | "Treat as healthcare infrastructure" rule in CLAUDE.md; servers supporting medical data get heightened controls |
| **ISO/IEC 27701** | Privacy information management (PIMS) | PII handling rules in agent prompts; audit logs track data-touching operations separately |
| **ISO/IEC 29100** | Privacy framework | Privacy-by-design in xtask templates; data minimization principle in agent instructions |
| **ISO 13485** | Medical device quality management | CAPA records, incident registry, evidence-based change control, formal skill review states, rebuild runbooks |

## Directory layout

```
aterik-ops-framework/
├── CLAUDE.md                  # Governance rules for Claude Code agents
├── AGENTS.md                  # Compatibility guide for non-Claude agents
├── README.md                  # This file
├── LICENSE                    # Apache-2.0
├── inventory/
│   └── example-hosts.toml     # Server inventory (example data)
├── servers/
│   └── example-server/        # Per-server state template
│       ├── profile.md         # Server profile (OS, role, owner)
│       ├── log.md             # Dual-log audit trail (local copy)
│       └── rebuild-runbook.md # Disaster recovery runbook
├── scripts/
│   └── lib/                   # Shared Python utilities (stdlib only)
├── kb/                        # Knowledge base — skill guides with review states
├── audit/                     # Auditor reports and verification tasks
├── capa/                      # Corrective and Preventive Action records
├── incidents/                 # Security incident records and breach register
├── xtasks/                    # Task management with INDEX.md registry
├── docs/
│   ├── GOVERNANCE.md          # Deep dive into the 3-role framework
│   ├── ISO-ALIGNMENT.md       # Full ISO clause mapping
│   └── case-studies/          # Real-world application examples
└── .claude/
    └── commands/              # Slash command definitions
```

## Slash commands

| Command | Description |
|---|---|
| `/server-status <host>` | Full health check of a server |
| `/fleet-status` | Quick status of all servers |
| `/security-audit <host>` | Security review of a server |
| `/session-end` | Wrap up session, commit, and push |

## CAPA example

A Corrective and Preventive Action (CAPA) record tracks the full lifecycle of an issue from detection through root cause analysis to verified resolution:

```markdown
# CAPA-0001: Unpatched OpenSSL on web-01

**Status:** Closed — verified resolved
**Severity:** High (CVE with known exploit)
**Detected by:** Auditor (scheduled security audit)
**Date detected:** 2025-11-14
**Date resolved:** 2025-11-15

## Description
Auditor's quarterly security audit found web-01 running OpenSSL 3.0.13,
which is vulnerable to CVE-2025-XXXXX (heap overflow in TLS handshake).

## Root cause
IT Admin had patched db-01 and jump-01 but missed web-01 due to
incomplete fleet-status check (only checked servers in the "database" group).

## Corrective action
1. IT Admin patched web-01 (openssl 3.0.13 → 3.0.15)
2. Dual-log entry created with before/after evidence

## Preventive action
1. PM updated `/fleet-status` command to check ALL servers, not just
   the requested group
2. Added "patch-verification" xtask template that auto-checks all
   fleet members after any security patch

## Verification
Auditor re-ran security audit on web-01: openssl 3.0.15 confirmed.
Full fleet sweep: all servers on 3.0.15.
```

## Getting started

### Prerequisites
- [Claude Code](https://github.com/anthropics/claude-code) CLI installed
- SSH access to your target servers
- Python 3.12+ (stdlib only — no pip dependencies)

### Quick start
```bash
git clone https://github.com/kenthuang-aterik/aterik-ops-framework.git
cd aterik-ops-framework

# Edit inventory with your servers
cp inventory/example-hosts.toml inventory/hosts.toml
vim inventory/hosts.toml

# Start a Claude Code session as IT Admin
claude

# Use natural language or slash commands
> "Check disk usage on web-01"
> /fleet-status
> /security-audit web-01
```

### Setting up multi-role governance
See [docs/GOVERNANCE.md](docs/GOVERNANCE.md) for the full guide on running three separate Claude Code sessions (PM, IT Admin, Auditor) with enforced separation of duties.

## Compatibility with other AI agents

This framework was built for Claude Code but the governance patterns apply to any agentic coding tool. See [AGENTS.md](AGENTS.md) for guidance on using this framework with OpenAI Codex CLI, Cursor Agent, Aider, or other tools.

## Background

This framework was created by [Kent Huang](https://aterik.com), a principal embedded systems engineer with 24 years of experience in medical devices, industrial automation, and embedded security. The governance patterns draw directly from regulated-environment disciplines (IEC 62304, ISO 13485, ISO 27001) applied throughout his career.

Contact: kent@aterik.com

## License

[Apache-2.0](LICENSE) — use freely, attribution appreciated.
