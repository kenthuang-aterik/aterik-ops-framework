# Evidence: xtask-0002 Add swap to monitor-01

**Executed by:** IT Admin
**Execution window:** 2026-04-19 23:21 UTC (single command batch)
**Risk gate:** disk space >4 GiB free (verified from xtask-0001 evidence: monitor-01 root disk 11% used, 40 GiB free) — proceed.

## BEFORE

```
               total        used        free      shared  buff/cache   available
Mem:           5.8Gi       1.1Gi       3.5Gi       5.3Mi       1.4Gi       4.7Gi
Swap:             0B          0B          0B
```

## Commands executed

```bash
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

### mkswap output
```
Setting up swapspace version 1, size = 2 GiB (2147479552 bytes)
no label, UUID=<UUID-redacted>
```

### fstab append
```
/swapfile none swap sw 0 0
```

## AFTER

```
               total        used        free      shared  buff/cache   available
Mem:           5.8Gi       1.1Gi       3.5Gi       5.3Mi       1.4Gi       4.7Gi
Swap:          2.0Gi          0B       2.0Gi
```

## Verification

| Check | Result |
|---|---|
| `Swap:` line in `free -h` shows 2.0Gi total | ✓ |
| `/etc/fstab` contains `/swapfile none swap sw 0 0` | ✓ (will persist across reboot) |
| Memory line unchanged (no regression) | ✓ (5.8Gi total, 1.1Gi used — identical to before) |
| Active sessions unchanged | ✓ |
| Swap currently at 0 B used (expected — no memory pressure yet) | ✓ |

All acceptance criteria met. CAPA-0002 status transitions `Open` → `Pending Verification`.
