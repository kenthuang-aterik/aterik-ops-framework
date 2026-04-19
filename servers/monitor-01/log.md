# Audit Log: monitor-01

```
[2026-04-19 23:02:44 UTC] [IT Admin] [monitor-01] [READ]
XTASK: xtask-0001-fleet-health-baseline
ACTION: health baseline snapshot
COMMAND: uptime -p; cat /proc/loadavg; df -h /; free -h; uname -r; lsb_release -ds; who | wc -l
OUTPUT:
  UPTIME: up 1 week, 2 days, 12 hours, 49 minutes
  LOAD: 0.05 0.09 0.06 (1m / 5m / 15m)
  DISK-ROOT: 45G total, 4.7G used (11%)
  MEMORY: 5.8Gi total, 1.1Gi used, 3.5Gi free
  SWAP: 0B total, 0B used ← NOTE: no swap configured
  KERNEL: 6.17.0-1010-oracle
  OS: Ubuntu 24.04.4 LTS
  SESSIONS: 4
FINDING: healthy resource utilization, but zero swap configured violates fleet standard (2–4 GiB expected). Flagged as CAPA-0002 candidate.
DUAL-LOG: servers/monitor-01/log.md + monitor-01:~/admin_audit.md
```

```
[2026-04-19 23:21:00 UTC] [IT Admin] [monitor-01] [WRITE]
XTASK: xtask-0002-add-swap-monitor-01
CAPA: CAPA-0002 corrective action
ACTION: configure 2 GiB swap with fstab persistence
BEFORE: Swap: 0B total, 0B used
COMMAND:
  sudo fallocate -l 2G /swapfile
  sudo chmod 600 /swapfile
  sudo mkswap /swapfile
  sudo swapon /swapfile
  echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
AFTER: Swap: 2.0Gi total, 0B used, 2.0Gi free
VERIFIED: free -h shows 2.0Gi total ✓; /etc/fstab contains /swapfile entry ✓
SIDE EFFECTS: none observed — memory line unchanged, active sessions unchanged
DUAL-LOG: servers/monitor-01/log.md + monitor-01:~/admin_audit.md
```

```
[2026-04-19 23:25:00 UTC] [Auditor] [monitor-01] [READ]
AUDIT: xtask-0002 verification
ACTION: independent verification of swap configuration
COMMAND: ssh monitor-01 "free -h; cat /etc/fstab | grep swap"
OUTPUT:
  Swap: 2.0Gi total, 0B used, 2.0Gi free
  /swapfile none swap sw 0 0
FINDING: ✓ matches IT Admin's evidence. CAPA-0002 verified resolved.
REPORT: capa/CAPA-0002-monitor-01-swap-missing.md (Verification section)
```
