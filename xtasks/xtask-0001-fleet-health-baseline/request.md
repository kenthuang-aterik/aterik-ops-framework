# Request: Fleet Health Baseline

**Submitted:** 2026-04-19 23:02 UTC
**Submitted by:** Project Manager (via scheduled xtask)
**Target:** all four fleet members (`jump-01`, `web-01`, `db-01`, `monitor-01`)

## Verbatim request
> Establish a baseline health snapshot for every server in the fleet. Capture
> uptime, load, root disk usage, memory, swap, kernel, OS version, and active
> session count. Read-only — no changes. Log as dual-log READ entries on each
> target. Produce an audit report summarizing findings and flagging anything
> anomalous.

## Acceptance criteria
- [ ] One [READ] dual-log entry per target in `servers/<host>/log.md`
- [ ] Matching `~/admin_audit.md` entry on each remote server
- [ ] Audit report filed in `audit/reports/`
- [ ] Any anomaly flagged for PM review (possibly CAPA creation)
- [ ] No mutation of server state; verify by diffing pre/post snapshot

## Risk classification
**Low** — read-only operations, no state mutation, no credentials touched.
