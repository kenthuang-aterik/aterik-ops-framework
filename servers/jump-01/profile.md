# Server Profile: jump-01

| Field | Value |
|---|---|
| Hostname | jump-01 |
| IP | 10.0.1.10 |
| OS | Ubuntu 24.04.4 LTS |
| Cloud | Oracle Cloud Infrastructure (OCI) |
| Role | Admin jump host — Claude Code agents run here (PM / IT Admin / Auditor sessions) |
| SSH user | ubuntu |
| Groups | core, admin |
| Data classification | Standard (handles no PII directly; manages access to PII-containing systems) |

## Services running
- `ccr` (Claude Code Router) as a system service
- Three persistent Claude Code sessions (PM / IT Admin / Auditor) in tmux
- Docker stack: message broker, web stack, outbound tunnels

## Notes
- Serves as the jump host for the rest of the fleet — all SSH access to production servers traverses this host
- 2 GB swap configured; see `log.md` for observed swap-pressure events
