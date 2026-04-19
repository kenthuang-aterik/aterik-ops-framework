# Plan: xtask-0001 Fleet Health Baseline

## Scope
Read-only data collection across four fleet members. No mutation.

## Target servers
| Host | Role | IP (per inventory) |
|---|---|---|
| jump-01 | admin jump host | 10.0.1.10 |
| web-01 | web services | 10.0.1.20 |
| db-01 | database | 10.0.1.30 |
| monitor-01 | monitoring | 10.0.1.40 |

## Commands per target
Executed as a single SSH block to minimize connection overhead:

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

## Dual-log entries (plan)
For each target, one `[READ]` entry in `servers/<host>/log.md` recording:
- Timestamp (UTC)
- XTASK identifier (xtask-0001)
- Action: health baseline snapshot
- Commands executed (verbatim)
- Output (pasted inline)

The same entry is appended to `~/admin_audit.md` on each remote server (dual-log discipline).

## Risk gate
- All commands are read-only (`uptime`, `df`, `free`, `uname`, `lsb_release`, `who`, `cat /proc/loadavg`)
- None require sudo
- None modify filesystem or running services
- Abort conditions: SSH connection failure (log as failure evidence, move on)

## Auditor verification plan
After IT Admin completes: Auditor re-runs a subset of the same commands (`uptime`, `df -h /`) against the same targets from an independent session, cross-checks that values are consistent (within reasonable drift for uptime and memory), and files `audit/reports/2026-04-19-fleet-health-baseline.md`.

## PM sign-off
Proceeding on IT Admin self-approval (Low-risk classification per request.md). PM review on the audit report closes the loop.
