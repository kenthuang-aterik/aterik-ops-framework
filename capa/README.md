# Corrective and Preventive Actions (CAPA)

CAPA is an ISO 13485 quality-management practice for tracking issues from detection through root cause analysis to verified resolution.

## When to create a CAPA record

- Security vulnerability found during audit
- Compliance gap identified by Auditor
- Process failure (e.g., change made without logging)
- Repeated operational issue (same type of error occurring multiple times)

## CAPA lifecycle

```
Detected → Root Cause Analysis → Corrective Action → Preventive Action → Verification → Closed
```

## File naming convention

```
capa/CAPA-NNNN-short-description.md
```

Example: `capa/CAPA-0001-unpatched-openssl.md`

## Template

```markdown
# CAPA-NNNN: [Short description]

**Status:** Open | In Progress | Pending Verification | Closed
**Severity:** Critical | High | Medium | Low
**Detected by:** [Role — IT Admin / Auditor / PM]
**Date detected:** YYYY-MM-DD
**Date resolved:** YYYY-MM-DD (blank if open)

## Description
[What was found, where, and how]

## Root cause
[Why did this happen?]

## Corrective action
[What was done to fix the immediate issue]

## Preventive action
[What was changed to prevent recurrence — process, automation, skill, or rule change]

## Verification
[How was the fix verified? By whom? Evidence?]
```

## See also
- `CAPA-0001-unpatched-openssl.md` — example walkthrough (included in README)
- `incidents/` — security incident records (separate from CAPA but may trigger CAPA creation)
