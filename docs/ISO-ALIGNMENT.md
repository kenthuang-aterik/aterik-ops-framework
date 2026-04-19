# ISO Standard Alignment Mapping

This framework is **aligned with the principles of** the following standards. This is a design goal, not a compliance certification claim.

## ISO/IEC 27001 — Information Security Management

| Clause | Requirement | Framework implementation |
|---|---|---|
| A.5 | Information security policies | `CLAUDE.md` — governance rules enforced by all three roles |
| A.6 | Organization of information security | 3-role separation (PM / IT Admin / Auditor) |
| A.8 | Asset management | `inventory/hosts.toml` — server registry; `servers/<host>/profile.md` — per-asset documentation |
| A.9 | Access control | Role-based SSH access; Auditor is read-only; pre-commit hook gates |
| A.12 | Operations security | Dual-log audit trail; change management via xtasks |
| A.16 | Information security incident management | `incidents/` — incident registry + breach register |
| A.18 | Compliance | Auditor role — periodic review + audit reports |

## ISO/IEC 27799 — Health Informatics Security

| Principle | Framework implementation |
|---|---|
| Healthcare data requires heightened controls | `CLAUDE.md` rule: "treat as healthcare infrastructure" for servers supporting medical data |
| Access to health information must be logged | Dual-log captures all data-touching operations |
| Security incidents affecting health data must be recorded | `incidents/` with severity classification |

## ISO/IEC 27701 — Privacy Information Management (PIMS)

| Principle | Framework implementation |
|---|---|
| PII handling must be controlled and documented | Agent prompt rules specify PII-awareness in xtask templates |
| Data processing activities must be logged | Dual-log records all READ and WRITE operations on servers containing PII |
| Privacy impact assessment | Xtask templates include "data sensitivity" field |

## ISO/IEC 29100 — Privacy Framework

| Principle | Framework implementation |
|---|---|
| Data minimization | Agent instructions: collect minimum data needed for the task |
| Purpose specification | Xtask records specify the purpose of each data access |
| Accountability | Dual-log + git history = full attribution chain |

## ISO 13485 — Medical Device Quality Management

| Clause | Requirement | Framework implementation |
|---|---|---|
| 4.2 | Documentation requirements | All operations documented in dual-log; git provides version history |
| 7.3 | Design and development | Xtask workflow: specification → execution → verification → evidence |
| 8.2 | Monitoring and measurement | Auditor role: independent verification of IT Admin work |
| 8.3 | Control of nonconforming product | Incident registry: track and contain issues |
| 8.5 | Improvement | `capa/` — Corrective and Preventive Action records; skills KB with formal review states |

## Notes on alignment vs. certification

- **Alignment** means the framework's design draws on the principles of these standards
- **Certification** requires formal audit by an accredited body — this framework is NOT certified
- Organizations using this framework may find it easier to achieve certification because the governance patterns are already in place
- The ISO 13485 alignment is the strongest and most unique aspect — applying medical-device QMS discipline to IT operations is unusual and deliberately chosen
