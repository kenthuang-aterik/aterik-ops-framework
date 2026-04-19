# Evidence: xtask-0001 Fleet Health Baseline

**Executed by:** IT Admin
**Execution window:** 2026-04-19 23:02:24 UTC → 23:02:47 UTC (≈23 seconds total)
**Host data anonymized per repository sanitization rules.**

## jump-01 (10.0.1.10)

```
UPTIME: up 3 weeks, 2 days, 18 hours, 16 minutes (load: 0.97, 1.04, 1.00)
DISK-ROOT: 45G total, 11G used (25%)
MEMORY: 5.8Gi total, 2.7Gi used, 1.8Gi free
SWAP: 2.0Gi total, 1.6Gi used
KERNEL: 6.17.0-1009-oracle
OS: Ubuntu 24.04.4 LTS
SESSIONS: 5 user sessions
```

**Observations:**
- Load consistently at ~1.0 across 1/5/15 min windows → steady workload, no recent spikes
- **Swap utilization 80% (1.6 of 2.0 GiB)** — memory pressure is real; warrants investigation
- 5 active sessions is normal for the admin jump host role (multi-role agent sessions)

## web-01 (10.0.1.20)

```
UPTIME: up 1 week, 15 hours, 25 minutes (load: 0.29, 0.08, 0.02)
DISK-ROOT: 45G total, 15G used (33%)
MEMORY: 5.8Gi total, 1.4Gi used, 1.8Gi free
SWAP: 4.0Gi total, 101Mi used
KERNEL: 6.17.0-1010-oracle
OS: Ubuntu 24.04.4 LTS
SESSIONS: 1 user sessions
```

**Observations:**
- Recent reboot (uptime ~7 days) — verify whether this was planned maintenance or unscheduled
- Load spike on 1-min window (0.29) but calm on 5/15 min — transient activity
- Swap barely touched, plenty of headroom ✓

## db-01 (10.0.1.30)

```
UPTIME: up 4 weeks, 3 days, 20 hours, 23 minutes (load: 0.00, 0.00, 0.00)
DISK-ROOT: 45G total, 16G used (36%)
MEMORY: 5.8Gi total, 729Mi used, 1.1Gi free
SWAP: 2.0Gi total, 0B used
KERNEL: 6.17.0-1009-oracle
OS: Ubuntu 24.04.4 LTS
SESSIONS: 1 user sessions
```

**Observations:**
- Longest uptime (31 days) — oldest kernel in the fleet (6.17.0-1009-oracle)
- **Load 0.00/0.00/0.00 across all three windows** — essentially idle. Warrants question: is this host actually serving traffic or can it be consolidated / reclaimed?
- Disk usage 36% is highest in fleet but still comfortable

## monitor-01 (10.0.1.40)

```
UPTIME: up 1 week, 2 days, 12 hours, 49 minutes (load: 0.05, 0.09, 0.06)
DISK-ROOT: 45G total, 4.7G used (11%)
MEMORY: 5.8Gi total, 1.1Gi used, 3.5Gi free
SWAP: 0B total, 0B used
KERNEL: 6.17.0-1010-oracle
OS: Ubuntu 24.04.4 LTS
SESSIONS: 4 user sessions
```

**Observations:**
- **No swap configured (0B total)** — inconsistent with rest of fleet (all other hosts have 2–4 GiB swap). Candidate for remediation.
- Load and memory comfortable; 11% disk is the lowest in fleet

## Cross-fleet summary

| Metric | jump-01 | web-01 | db-01 | monitor-01 | Fleet observation |
|---|---|---|---|---|---|
| Uptime | 23 d | 7 d | 31 d | 9 d | Mixed; no coordinated reboot cycle |
| Load (1m) | 0.97 | 0.29 | 0.00 | 0.05 | db-01 fully idle |
| Disk used | 25% | 33% | 36% | 11% | All comfortable (<40%) |
| Mem used | 47% | 24% | 13% | 19% | jump-01 highest — correlates with swap pressure |
| Swap configured | 2 GiB | 4 GiB | 2 GiB | **0** | **Inconsistent** (monitor-01 outlier) |
| Swap used | **1.6 GiB** | 101 MiB | 0 B | 0 B | **jump-01 swap pressure** |
| Kernel | 1009-oracle | 1010-oracle | 1009-oracle | 1010-oracle | **Drift**: 2× 1009 / 2× 1010 |
| OS | 24.04.4 | 24.04.4 | 24.04.4 | 24.04.4 | Consistent ✓ |

## Findings that warrant follow-up

| # | Finding | Proposed follow-up |
|---|---|---|
| F-1 | jump-01 swap at 80% capacity | Create xtask to investigate memory pressure; consider memory upgrade or workload redistribution |
| F-2 | monitor-01 has no swap configured | Open CAPA — inconsistent with fleet standard |
| F-3 | Kernel drift (6.17.0-1009 vs 6.17.0-1010) | Create xtask to patch 1009 → 1010 across jump-01 and db-01 during next maintenance window |
| F-4 | db-01 load 0.00 sustained | Audit next quarter to confirm whether the host has a real role or is a candidate for consolidation |

Each of F-1 through F-4 will become its own xtask or CAPA record. No emergency action required; fleet is in healthy operational range.
