# Server Profile: db-01

| Field | Value |
|---|---|
| Hostname | db-01 |
| IP | 10.0.1.30 |
| OS | Ubuntu 24.04.4 LTS |
| Cloud | Oracle Cloud Infrastructure (OCI) |
| Role | Database tier |
| SSH user | ubuntu |
| Groups | database, production |
| Data classification | Heightened (handles PII — ISO 27799 / 27701 controls apply) |

## Services running
- Database engine (configuration details not disclosed)
- Scheduled backup agents

## Notes
- Healthcare-data-grade controls per CLAUDE.md rule ("treat as healthcare infrastructure")
- 2 GB swap configured; kernel 6.17.0-1009-oracle (drift flagged — see xtask-0001 F-3)
