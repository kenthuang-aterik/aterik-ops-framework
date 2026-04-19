# Case Study: Governing Cloudflare Tunnel Lifecycle

This case study shows how the 3-role governance framework was applied to manage Cloudflare Tunnel deployments for internal service publishing.

## Context (anonymized)

A small fleet of internal services — web-based SSH terminals, monitoring dashboards, MQTT broker interfaces — needed authenticated access via Cloudflare Tunnels with CF Access email OTP. This is a typical pattern for regulated infrastructure where:

- Services must not be exposed to the public internet without authentication
- Access events must be logged
- Tunnel configurations must be version-controlled and auditable
- Rotation and retirement of tunnels must follow a documented process

## Governance workflow

### 1. Service publication request (xtask creation)

IT Admin receives request: "Publish internal monitoring dashboard via CF tunnel with email OTP gating."

IT Admin immediately creates an xtask branch:
```
xtasks/publish-monitoring-dashboard/
├── request.md     # verbatim user request + context
├── plan.md        # IT Admin's execution plan
├── evidence.md    # command output, before/after state
└── status.md      # current xtask status
```

### 2. Execution (IT Admin)

IT Admin executes the tunnel setup:
- Creates tunnel configuration
- Configures CF Access policy (email OTP, allowed addresses)
- Tests connectivity
- Logs every step to dual-log (local + remote)

### 3. Audit (Auditor)

Auditor reviews the deployment in a separate session:
- Verifies tunnel is configured with email OTP (not open to public)
- Checks TLS certificates are valid
- Confirms no unintended public paths leak
- Verifies dual-log entries are complete and accurate
- Produces audit report in `audit/reports/`

### 4. PM review

PM reviews the audit report:
- Approves the deployment or requests remediation
- If the xtask involved a novel pattern, prompts IT Admin to create a skill in `kb/`

## Tunnel lifecycle management

| Phase | Actor | Evidence required |
|---|---|---|
| Provision | IT Admin | Tunnel config, CF Access policy, connectivity test |
| Periodic review (quarterly) | Auditor | Access policy still appropriate, certs valid, no public leaks |
| Rotation | IT Admin (triggered by PM or schedule) | Old tunnel decommissioned, new tunnel verified, dual-log records both |
| Retirement | IT Admin (PM-approved) | Service confirmed offline, tunnel deleted, DNS cleaned up |

## What the framework provides

- **Per-service xtask records** — full lifecycle from request through deployment through rotation
- **Tunnel rotation runbook** — documented cadence and procedure
- **Access policy review** — Auditor checks quarterly as part of scheduled security audit
- **CAPA integration** — if a tunnel is misconfigured (e.g., missing OTP gate), the corrective action is tracked in `capa/`

## What this case study does NOT include

- Actual Cloudflare API tokens or account identifiers
- Production tunnel configurations or service names
- Real domain names or IP addresses
- Specific incident details from the production environment

The patterns described are drawn from real production operations but all identifying details have been removed.
