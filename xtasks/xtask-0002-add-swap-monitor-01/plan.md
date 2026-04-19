# Plan: xtask-0002 Add swap to monitor-01

## Commands (exact sequence)

```bash
ssh monitor-01 '
  # BEFORE snapshot
  free -h

  # Apply
  sudo fallocate -l 2G /swapfile
  sudo chmod 600 /swapfile
  sudo mkswap /swapfile
  sudo swapon /swapfile
  echo "/swapfile none swap sw 0 0" | sudo tee -a /etc/fstab

  # AFTER snapshot
  free -h
  grep swap /etc/fstab
  swapon --show
'
```

## Evidence to capture
- `free -h` output both before and after
- `mkswap` output (shows UUID of the new swap area)
- `/etc/fstab` contents (grep for swap line) confirming persistence
- `swapon --show` confirming swap is active

## Dual-log entry
One `[WRITE]` entry in `servers/monitor-01/log.md` recording the complete
before/command/after evidence, plus matching entry in remote
`~/admin_audit.md`.

## Rollback (if needed, not expected)
```bash
sudo swapoff /swapfile
sudo sed -i '/\/swapfile none swap/d' /etc/fstab
sudo rm /swapfile
```

## Auditor verification plan
Auditor will SSH to monitor-01 independently, run `free -h` and `cat /etc/fstab`,
confirm swap is 2.0 Gi and fstab entry exists. Also verify no other services
were impacted (load, memory, active sessions consistent with pre-change).

## Risk gate — proceed / abort conditions
- **Proceed if:** `/` disk has >4 GiB free (leaves headroom after 2 GiB allocation)
- **Abort if:** `free -h` before-snapshot shows swap already configured (don't stack)
- **Abort if:** `fallocate` fails (insufficient disk; escalate to PM)
