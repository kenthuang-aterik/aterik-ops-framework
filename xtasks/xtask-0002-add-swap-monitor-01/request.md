# Request: Configure swap on monitor-01

**Submitted:** 2026-04-19 23:20 UTC
**Submitted by:** Project Manager (in response to CAPA-0002 corrective action)
**Target:** monitor-01 (10.0.1.40)
**Parent CAPA:** CAPA-0002 — monitor-01 missing swap (fleet-standard inconsistency)

## Verbatim request
> monitor-01 currently has zero swap configured (`free -h` shows `Swap: 0B total`).
> Fleet standard per the rebuild runbook is 2 GiB minimum swap, persisted via
> /etc/fstab. Bring monitor-01 into compliance with the standard.

## Acceptance criteria
- [ ] 2 GiB `/swapfile` created with 0600 permissions
- [ ] Swap active (`swapon --show` lists the swapfile)
- [ ] Persistent across reboot (entry in `/etc/fstab`)
- [ ] `free -h` shows `Swap: 2.0Gi total`
- [ ] Dual-log entry in `servers/monitor-01/log.md` + remote `~/admin_audit.md`
- [ ] CAPA-0002 status transitioned from `Open` → `Pending Verification`

## Risk classification
**Low** — swap addition on a running system is a standard operation with no service impact. Rollback (`swapoff /swapfile && rm /swapfile && edit /etc/fstab`) is trivial if needed.
