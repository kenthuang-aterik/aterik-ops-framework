# Three-Role Governance Framework

## Why three roles?

Separation of duties is a fundamental security principle: the person who executes a change should not be the same person who verifies it. In traditional IT operations, this is enforced by organizational structure. In AI-agent operations, we enforce it at the **process level** — each role runs as a separate, persistent agent session in its own working directory.

## Role definitions

### Project Manager (PM)

**Responsibility:** Owns the project's structure, rules, and quality.

- Maintains and updates `CLAUDE.md` (the governance rules themselves)
- Reviews Auditor's audit reports and improves the framework accordingly
- Approves skills in `kb/` — only the PM can change status from `to_be_reviewed` to `approved`
- Manages project-level decisions (which standards to align with, which servers to onboard)
- **Must follow dual-log discipline** when accessing servers (no role is exempt)

**Session setup:**
```bash
cd workspace-pm/
claude --resume "pm-session"
```

### IT Admin (default role)

**Responsibility:** Executes server work. The log IS the deliverable.

- Operates as a **headless autonomous agent** during xtask execution — makes decisions independently, records reasoning, proceeds without asking (exception: High-Risk Change Approval safety gates)
- Logs every action to dual-log (local `servers/<host>/log.md` + remote `~/admin_audit.md`)
- Creates xtask branches immediately and unconditionally before evaluating feasibility
- Provides evidence of completion: command output, verification checks, before/after state
- After completing a tough xtask, creates a **draft skill** in `kb/` (status: `to_be_reviewed`)
- On failure: saves findings and sets status — never leaves an xtask in limbo, never asks the user how to proceed

**Session setup:**
```bash
cd workspace-admin/
claude --resume "admin-session"
```

### Auditor

**Responsibility:** Reviews IT Admin work for compliance. Trust but verify.

- Reviews IT Admin's xtask completion for: evidence quality, log completeness, security posture
- Verifies server state independently via SSH (does NOT trust IT Admin's reported state)
- Produces audit reports in `audit/reports/`
- Flags non-compliance for PM review
- **Must follow dual-log discipline** when accessing servers
- Cannot modify server state — read-only verification only (exception: creating `~/admin_audit.md` if missing)

**Session setup:**
```bash
cd workspace-auditor/
claude --resume "audit-session"
```

## Enforcement mechanisms

### Pre-commit hook
A git pre-commit hook blocks commits that touch files under `servers/` without a corresponding update to `log.md`. This prevents un-logged changes from entering the repository.

### Dual-log verification
At session start, the IT Admin agent verifies that `~/admin_audit.md` exists on all target servers. If missing, the session creates it before proceeding.

### Skill review workflow
Skills in `kb/` have a formal status field:
- `draft` — IT Admin created it after a tough xtask
- `to_be_reviewed` — IT Admin submitted it for PM review
- `approved` — PM verified and approved
- `deprecated` — superseded by a newer skill

Only the PM can transition a skill to `approved` status. IT Admin and Auditor can reference approved skills but cannot modify their status.

## Setting up multi-role governance from scratch

1. Clone this repository three times into separate directories:
   ```bash
   git clone <repo> project-pm
   git clone <repo> project-admin
   git clone <repo> project-auditor
   ```

2. Each directory runs its own Claude Code session. They share the same git remote but work on separate branches or use the xtask branching workflow.

3. The PM session starts first: reviews `CLAUDE.md`, sets up initial `inventory/hosts.toml`, onboards the first server.

4. The IT Admin session handles day-to-day operations: xtasks, maintenance, patching.

5. The Auditor session runs periodically (daily, weekly, or on-demand): reviews IT Admin's recent work, produces audit reports.

6. The PM reviews audit reports and iterates on the framework.

## Recommended cadence

| Activity | Frequency | Role |
|---|---|---|
| Server maintenance (patching, config changes) | Daily or as-needed | IT Admin |
| Audit of recent changes | Weekly | Auditor |
| Framework review (rules, skills, procedures) | Monthly | PM |
| Full security audit of all servers | Quarterly | Auditor |
| CAPA review (open corrective actions) | Monthly | PM |
