# incidents/

Security incident records and breach register. Anything that affected production availability, security posture, or data integrity is recorded here.

Incidents are separate from CAPA records (`capa/`): an incident describes **what happened**; a CAPA describes **what was changed to prevent recurrence**. An incident may trigger one or more CAPA records.

## Directory structure

```
incidents/
├── INC-0001-<short-slug>.md
├── INC-0002-<short-slug>.md
└── ...
```

## Incident template

```markdown
# INC-NNNN: <short title>

**Severity:** Critical | High | Medium | Low
**Status:** Open | Contained | Resolved | Closed
**Detected:** YYYY-MM-DD HH:MM UTC
**Detected by:** <role / source>
**Affected systems:** <server hostnames or services>

## Timeline
- HH:MM — <event>
- HH:MM — <detection>
- HH:MM — <containment>
- HH:MM — <resolution>

## Impact
<user-facing impact, data impact, downtime duration>

## Root cause
<technical explanation of what went wrong>

## Containment
<what was done immediately to stop the bleeding>

## Resolution
<what was done to restore normal operation>

## Follow-up
- CAPA-NNNN opened (preventive action)
- Audit report: audit/reports/...
```

## Breach register

For security incidents specifically (data exposure, unauthorized access, credential compromise), an entry is also made in a separate breach register. The breach register is **append-only** and must include every incident that could qualify as a reportable breach under applicable regulations (GDPR, HIPAA, etc.).

ISO/IEC 27001 clause A.16 addresses incident management; this directory is the framework's implementation.
