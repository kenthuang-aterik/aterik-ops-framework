# /xtask

Create a new xtask — the standard unit of tracked work in this framework.

## Usage
```
/xtask <short-slug>
```

Example: `/xtask fleet-health-baseline` → creates `xtasks/xtask-NNNN-fleet-health-baseline/`

## Instructions (what Claude does when this command is invoked)

1. **Compute the next sequence number** (`NNNN`):
   - List existing `xtasks/xtask-*` directories
   - Parse the highest `NNNN` and add 1
   - Zero-pad to 4 digits
   - This number is global across the repo and never reused

2. **Create the xtask directory:**
   ```
   xtasks/xtask-NNNN-<slug>/
   ├── request.md      # verbatim request + acceptance criteria + risk classification
   ├── plan.md         # execution plan (created before any work begins)
   ├── evidence.md     # populated during execution — command output, before/after
   └── status.md       # starts as "proposed", transitions through lifecycle
   ```

3. **Populate `request.md`** with the verbatim user request (do NOT paraphrase), acceptance criteria, and risk classification (Low / Medium / High).

4. **Initialize `status.md`:**
   ```markdown
   # Status: proposed
   Created: YYYY-MM-DD HH:MM UTC
   Last transition: (none yet)
   ```

5. **Wait for the PM role to approve** before transitioning to `in-progress`. (For Low-risk xtasks, IT Admin may self-approve and proceed immediately, but must still transition the status explicitly.)

## Required dual-log entries

When this command runs, no server is touched yet, so no dual-log entries are created. The first dual-log entry appears when IT Admin executes the first server command during the xtask.

## Status lifecycle
```
proposed → in-progress → verified → closed
              ↓
           failed (with lessons-learned in evidence.md)
```

## Related
- `xtasks/README.md` — full xtask conventions
- CAPA records (`../capa/`) may reference xtasks as the source of corrective actions
- Audit reports (`../audit/reports/`) reference xtasks when verifying Admin work
