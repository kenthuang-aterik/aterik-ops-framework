# Case Study: Fleet Health Baseline with the Governance Framework

This case study walks through a real read-only fleet health baseline executed inside the framework, showing how the 3-role governance pattern produces an auditable outcome from a simple operation.

All data has been anonymized per the repository sanitization rules. The underlying operation is real; the hostnames, IPs, and identifying details are generic substitutions.

## The request

A scheduled xtask asked the fleet's four servers to be sampled for baseline metrics: uptime, load, disk, memory, swap, kernel, OS version, active sessions. Read-only, low-risk, no mutation.

## How the xtask flowed through the framework

### 1. Xtask creation (IT Admin)

The request became `xtasks/xtask-0001-fleet-health-baseline/` with four files:

- `request.md` — verbatim request + acceptance criteria + risk classification (Low)
- `plan.md` — target list, command block, dual-log plan, risk gate, auditor verification plan
- `evidence.md` — populated during execution
- `status.md` — lifecycle tracking

Because the risk classification was Low, IT Admin self-approved and proceeded. The status.md transitioned `proposed` → `in-progress`.

### 2. Execution (IT Admin)

A single SSH block per target gathered all metrics:

```bash
ssh <host> '
  echo "UPTIME: $(uptime -p) (load: $(cat /proc/loadavg | cut -d" " -f1-3))"
  echo "DISK-ROOT: $(df -h / | awk "NR==2{print \$2\" total, \"\$3\" used (\"\$5\")\"}")"
  echo "MEMORY: $(free -h | awk "/^Mem:/{print \$2\" total, \"\$3\" used, \"\$4\" free\"}")"
  echo "SWAP: $(free -h | awk "/^Swap:/{print \$2\" total, \"\$3\" used\"}")"
  echo "KERNEL: $(uname -r)"
  echo "OS: $(lsb_release -ds 2>/dev/null)"
  echo "SESSIONS: $(who | wc -l) user sessions"
'
```

Total wall-clock execution time: ≈23 seconds across all four targets.

### 3. Dual-log discipline

Every target received a `[READ]` entry in `servers/<host>/log.md` (committed to git) AND a matching entry in `~/admin_audit.md` on the remote server (persisted on the server itself). If either write failed, the xtask would move to `failed` status with the reason recorded.

See the actual entries:
- [jump-01 log](../../servers/jump-01/log.md)
- [web-01 log](../../servers/web-01/log.md)
- [db-01 log](../../servers/db-01/log.md)
- [monitor-01 log](../../servers/monitor-01/log.md)

### 4. Findings flagged

IT Admin's `evidence.md` surfaced four items worth follow-up:

| # | Finding |
|---|---|
| F-1 | jump-01 swap at 80% — memory pressure |
| F-2 | monitor-01 has no swap configured — fleet-standard inconsistency |
| F-3 | Kernel drift: 2 hosts on `6.17.0-1009-oracle`, 2 on `-1010` |
| F-4 | db-01 load 0.00 sustained across all windows — question role utilization |

### 5. Auditor verification

The Auditor ran a subset of the same commands against two sample targets (jump-01 and db-01) from an independent session, compared values, and cross-checked IT Admin's evidence for completeness and format.

Report filed: [`audit/reports/2026-04-19-fleet-health-baseline.md`](../../audit/reports/2026-04-19-fleet-health-baseline.md)

The Auditor confirmed all four findings, endorsed F-1 through F-4, and recommended concrete follow-up actions including a CAPA-0002 for the fleet consistency gap (F-2).

### 6. Status closure and follow-up spawn

The xtask status transitioned `in-progress` → `verified`. From this one baseline, three new work items were identified:

- **xtask-0002** (pending): investigate jump-01 memory pressure
- **xtask-0003** (pending): plan kernel upgrade 6.17.0-1009 → 6.17.0-1010 across jump-01 and db-01
- **CAPA-0002** (pending): monitor-01 swap configuration — a process consistency gap, not just a single-host issue

This is the framework working as designed: every operation, no matter how small, produces structured follow-up with clear ownership.

## What this case study demonstrates

1. **Read-only operations are logged with the same discipline as writes.** There is no "not worth logging" threshold.
2. **A single xtask is the atomic unit of audit.** Evidence, plan, status, and acceptance criteria all live together.
3. **Auditor verification is independent.** The Auditor re-runs commands rather than trusting IT Admin's reported state.
4. **Findings spawn downstream work automatically.** Nothing is left as a loose observation in a status update.
5. **ISO alignment is concrete, not aspirational.** This one xtask touches clauses from ISO/IEC 27001 (A.12.1.3 capacity management; A.12.6.1 vulnerability management) and ISO 13485 (8.2.3 monitoring and measurement).

## What this case study does NOT demonstrate

- Handling of a write operation (patches, config changes) — see the README's dual-log example for that
- Handling of a failure — see `xtasks/README.md` for the `failed` status lifecycle
- Handling of a High-risk change — those require explicit PM pre-approval, not IT Admin self-approval
- Cross-role conflict resolution — when Auditor finds IT Admin's work deficient, PM becomes the decider

## Reproduce this in your own fleet

1. Clone this repository
2. Edit `inventory/hosts.toml` to list your real servers
3. Ensure SSH access from your admin host to each target
4. Start a Claude Code session: `claude`
5. Run: `/xtask fleet-health-baseline`
6. Follow the prompts — the agent will create the xtask, execute, log, and prompt for Auditor review

The framework handles the discipline. You handle the decision about what to do with the findings.
