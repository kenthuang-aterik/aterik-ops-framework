# CAPA-0002: monitor-01 missing swap — fleet-standard inconsistency

**Status:** Closed — verified resolved
**Severity:** Medium (no immediate outage risk, but violates fleet consistency standard)
**Detected by:** Auditor (during xtask-0001 fleet health baseline review)
**Date detected:** 2026-04-19
**Date resolved:** 2026-04-19

## Description

During the fleet health baseline (xtask-0001), the Auditor verified that monitor-01 had **zero swap configured** (`Swap: 0B total`), while the other three fleet members each had 2–4 GiB of swap. This violates the fleet standard documented in the server rebuild runbook template (`servers/example-server/rebuild-runbook.md`), which specifies 2 GiB minimum swap with persistence via `/etc/fstab`.

The inconsistency was not an active incident — monitor-01's memory utilization was healthy at the time of detection (1.1 GiB / 5.8 GiB used). However, the absence of swap removes a safety margin that the rest of the fleet relies on, particularly for burst workloads or memory-pressure events.

## Root cause

monitor-01 was provisioned before the rebuild runbook template was formalized. The runbook was authored after the server was already running. Because the onboarding process didn't include a post-provisioning audit against the runbook, the gap persisted undetected until xtask-0001 surfaced it.

Root cause is therefore **process**, not technical: no mechanism ensured that pre-existing servers were retroactively brought into compliance when the standard was established.

## Corrective action

Executed as **xtask-0002-add-swap-monitor-01** (see `xtasks/xtask-0002-add-swap-monitor-01/`):

1. IT Admin created 2 GiB `/swapfile` on monitor-01
2. Set 0600 permissions, formatted with `mkswap`, activated via `swapon`
3. Appended `/swapfile none swap sw 0 0` to `/etc/fstab` for persistence across reboots
4. Dual-log entry recorded in `servers/monitor-01/log.md` + remote `~/admin_audit.md`
5. `free -h` AFTER snapshot confirmed `Swap: 2.0Gi total`

Verification: Auditor ran `free -h` and `cat /etc/fstab` against monitor-01 from an independent SSH session; values match IT Admin's evidence.

## Preventive action

The corrective action above fixes this one host. The PREVENTIVE action prevents recurrence on other hosts (including future onboarding):

1. **Update rebuild runbook template** (`servers/example-server/rebuild-runbook.md`) to make the swap-configuration step more prominent — move from a mid-document step to a **required post-provisioning checklist item**
2. **Add fleet-audit xtask template** that compares each server's state against runbook-documented standards, flagging any drift
3. **Recommend quarterly fleet-consistency audit** (add to Auditor's standing agenda) to catch similar drift early

The preventive action items above are tracked as **xtask-0004-runbook-template-update** (not yet opened). CAPA-0002 is closed on the basis of the corrective action being complete; the preventive items are separate future work.

## Verification

- [x] IT Admin's evidence shows `Swap: 2.0Gi total` after the change
- [x] Auditor independently verified via SSH — values match
- [x] `/etc/fstab` entry present — will persist across reboot
- [x] No side-effects observed (memory line unchanged, no active sessions disrupted)
- [x] monitor-01 now matches fleet standard (all 4 fleet members have 2–4 GiB swap configured)

## Related artefacts

- xtask-0001 (detection): `xtasks/xtask-0001-fleet-health-baseline/`
- xtask-0002 (corrective action): `xtasks/xtask-0002-add-swap-monitor-01/`
- Audit report: `audit/reports/2026-04-19-fleet-health-baseline.md` (finding F-2)
- Affected server log: `servers/monitor-01/log.md`

## ISO alignment

- **ISO/IEC 27001 A.12.1.3** — Capacity management: this CAPA ensures monitor-01 has the same capacity safety-margin as the rest of the fleet
- **ISO 13485 8.5.2 / 8.5.3** — Corrective and preventive action: this record formally documents the root cause, corrective action, preventive action, and verification — the four-part CAPA structure required by the standard
