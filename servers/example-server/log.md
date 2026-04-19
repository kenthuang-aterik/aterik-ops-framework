# Audit Log: web-01

> This is an anonymized excerpt showing the dual-log format. Real logs are not disclosed.

---

```
[2025-11-15 14:32:07 UTC] [IT Admin] [web-01] [WRITE]
XTASK: security-patch-openssl
ACTION: apt upgrade openssl (CVE-2025-XXXXX patch)
BEFORE: openssl 3.0.13
COMMAND: sudo apt-get update && sudo apt-get install -y openssl
AFTER: openssl 3.0.15
VERIFIED: openssl version → 3.0.15 ✓
DUAL-LOG: servers/web-01/log.md + web-01:~/admin_audit.md
```

```
[2025-11-15 14:35:22 UTC] [IT Admin] [web-01] [READ]
XTASK: security-patch-openssl
ACTION: verify patch applied correctly
COMMAND: dpkg -l openssl | grep openssl
OUTPUT: ii  openssl  3.0.15-1ubuntu1  arm64  Secure Sockets Layer toolkit
VERIFIED: ✓ matches expected version
```

```
[2025-11-20 09:12:44 UTC] [Auditor] [web-01] [READ]
AUDIT: quarterly-security-review-Q4-2025
ACTION: independent verification of openssl patch
COMMAND: ssh web-01 "openssl version"
OUTPUT: OpenSSL 3.0.15 15 Nov 2025 (Library: OpenSSL 3.0.15 15 Nov 2025)
FINDING: ✓ Patch confirmed. Matches IT Admin log entry from 2025-11-15.
REPORT: audit/reports/Q4-2025-security-review.md
```

```
[2025-12-01 10:05:33 UTC] [IT Admin] [web-01] [WRITE]
XTASK: rotate-tls-cert
ACTION: renew self-signed origin certificate
BEFORE: expires 2025-12-15
COMMAND: openssl req -x509 -nodes -days 365 -newkey rsa:2048 ...
AFTER: expires 2026-12-01
VERIFIED: curl -vk https://localhost:443 → cert valid until Dec 2026 ✓
DUAL-LOG: servers/web-01/log.md + web-01:~/admin_audit.md
```
