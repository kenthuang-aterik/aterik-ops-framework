# xtasks/

Task management for server work. Every non-trivial operation is an xtask: from receipt of a user request through execution, evidence gathering, and verification.

## Why xtasks exist

Xtasks create an unambiguous audit trail for every change:

- **Request is captured verbatim** before any work begins (no misremembering what the user asked for)
- **Plan is written before execution** (forces the agent to think, then act)
- **Evidence is collected during execution** (command output, before/after state, verification checks)
- **Status is tracked to closure** (no xtasks left in limbo)

## Directory structure

```
xtasks/
├── INDEX.md                                    # Registry of all xtasks (active + archived)
├── xtask-NNNN-<short-slug>/                    # e.g. xtask-0001-fleet-health-baseline
│   ├── request.md                              # Original user request, verbatim
│   ├── plan.md                                 # Agent's plan before execution
│   ├── evidence.md                             # Command output, before/after, verification
│   └── status.md                               # proposed | in-progress | verified | failed | closed
└── ...
```

## Naming convention

All xtasks use the format `xtask-NNNN-<short-slug>` where:
- `NNNN` is a zero-padded 4-digit sequence number (global across the repo, never reused)
- `<short-slug>` is a lowercase hyphenated description (≤40 chars)

This parallels the `CAPA-NNNN-<slug>` convention (`capa/` directory) — xtasks and CAPAs use different prefixes but the same numbering discipline. An xtask may reference a CAPA (and vice versa) via their identifiers.

## Xtask lifecycle

```
proposed → in-progress → verified → closed
              ↓
           failed (with lessons-learned in evidence.md)
```

On failure, the IT Admin saves findings and sets status to `failed` — never leaves an xtask in limbo, never asks the user how to proceed without first recording the attempt.

## Creating an xtask

Xtasks are created **immediately and unconditionally** when a request arrives, before evaluating feasibility. The branch is the workspace and the audit trail. If the xtask later turns out to be infeasible or unnecessary, it's still recorded — with a status and rationale.

## See also
- Pre-commit hook enforces `servers/<host>/log.md` update alongside any xtask touching a server
- CAPA records (`../capa/`) may reference xtasks as the source of corrective actions
