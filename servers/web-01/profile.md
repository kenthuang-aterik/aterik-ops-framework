# Server Profile: web-01

| Field | Value |
|---|---|
| Hostname | web-01 |
| IP | 10.0.1.20 |
| OS | Ubuntu 24.04.4 LTS |
| Cloud | Oracle Cloud Infrastructure (OCI) |
| Role | Web services — public-facing |
| SSH user | ubuntu |
| Groups | web, production |
| Data classification | Standard (no PII) |

## Services running
- nginx (reverse proxy)
- Authenticated browser instance for controlled web operations
- Cloudflare Tunnel (email-OTP gated)

## Notes
- TLS termination at Cloudflare edge; origin uses self-signed cert
- 4 GB swap configured
