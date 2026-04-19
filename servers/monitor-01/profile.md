# Server Profile: monitor-01

| Field | Value |
|---|---|
| Hostname | monitor-01 |
| IP | 10.0.1.40 |
| OS | Ubuntu 24.04.4 LTS |
| Cloud | Oracle Cloud Infrastructure (OCI) |
| Role | Monitoring / observability |
| SSH user | ubuntu |
| Groups | monitoring, core |
| Data classification | Standard (metrics only; no PII) |

## Services running
- Metrics ingestion (configuration details not disclosed)
- Scheduled health probes against the rest of the fleet

## Notes
- **Flagged:** no swap currently configured — inconsistent with fleet standard. See CAPA-0002 (pending).
