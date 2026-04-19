# Server Profile: web-01

| Field | Value |
|---|---|
| Hostname | web-01 |
| IP | 10.0.1.20 |
| OS | Ubuntu 24.04 LTS (aarch64) |
| Cloud | Oracle Cloud Infrastructure (OCI) |
| Role | Web server — public-facing services |
| SSH user | ubuntu |
| Groups | web, production |
| Data classification | Standard (no PII) |
| Onboarded | 2025-09-15 |
| Last audit | 2026-01-20 |
| Rebuild runbook | [rebuild-runbook.md](rebuild-runbook.md) |

## Services running
- nginx (reverse proxy)
- Node.js application (port 3000)
- Cloudflare Tunnel (authenticated access to admin panel)

## Notes
- TLS termination at Cloudflare edge; origin uses self-signed cert
- Swap configured: 2 GB `/swapfile`
- Fail2ban active (SSH brute-force protection)
