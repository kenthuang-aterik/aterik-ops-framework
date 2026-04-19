# Audit Log: jump-01

```
[2026-04-19 23:02:24 UTC] [IT Admin] [jump-01] [READ]
XTASK: xtask-0001-fleet-health-baseline
ACTION: health baseline snapshot
COMMAND: uptime -p; cat /proc/loadavg; df -h /; free -h; uname -r; lsb_release -ds; who | wc -l
OUTPUT:
  UPTIME: up 3 weeks, 2 days, 18 hours, 16 minutes
  LOAD: 0.97 1.04 1.00 (1m / 5m / 15m)
  DISK-ROOT: 45G total, 11G used (25%)
  MEMORY: 5.8Gi total, 2.7Gi used, 1.8Gi free
  SWAP: 2.0Gi total, 1.6Gi used ← NOTE: swap 80% utilized
  KERNEL: 6.17.0-1009-oracle
  OS: Ubuntu 24.04.4 LTS
  SESSIONS: 5
FINDING: swap pressure flagged for follow-up (see evidence.md F-1); kernel drift flagged for follow-up (see F-3)
DUAL-LOG: servers/jump-01/log.md + jump-01:~/admin_audit.md
```
