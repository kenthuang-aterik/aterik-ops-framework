# audit/

Audit reports produced by the Auditor role. The Auditor reviews IT Admin work for compliance, verifies server state independently via SSH, and files reports here.

## Directory structure

```
audit/
├── reports/            # Completed audit reports
│   └── YYYY-MM-<topic>.md
└── xtasks/             # Auditor's active verification xtasks (in-flight reviews)
```

## Report naming

| Type | Filename convention |
|---|---|
| Quarterly security review | `reports/YYYY-QN-security-review.md` |
| Post-change audit | `reports/YYYY-MM-DD-<xtask-name>-audit.md` |
| Ad-hoc investigation | `reports/YYYY-MM-DD-<topic>.md` |

## Report template

```markdown
# Audit Report: <topic>

**Auditor:** <agent session / human>
**Date:** YYYY-MM-DD
**Scope:** <servers, xtasks, or change windows reviewed>

## Findings
- [PASS/FAIL] <specific check> — <evidence>

## Recommendations
- <what should change to prevent future findings>

## Follow-up
- CAPA-NNNN opened for <finding> (if applicable)
```

## Auditor rules

- Cannot modify server state. Read-only SSH only. Exception: creating `~/admin_audit.md` if missing.
- Must follow dual-log discipline when accessing servers (no role is exempt).
- Reports finding failures automatically trigger PM review.
