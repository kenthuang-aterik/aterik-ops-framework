# Knowledge Base — Skill Guides

Skills are reusable procedural guides created by the IT Admin after completing tough xtasks. They capture the "how I did it" knowledge so future operations are faster and more consistent.

## Skill review workflow

```
IT Admin creates skill (status: draft)
    → IT Admin submits for review (status: to_be_reviewed)
    → PM reviews + approves (status: approved)
    → [optional] PM deprecates when superseded (status: deprecated)
```

**Only the PM can transition a skill to `approved` status.** IT Admin and Auditor can reference approved skills but cannot modify their status.

## Skill template

```markdown
# Skill: [Short title]

**Status:** draft | to_be_reviewed | approved | deprecated
**Created by:** IT Admin
**Created after xtask:** [xtask reference]
**Approved by:** [PM, if approved]
**Last updated:** YYYY-MM-DD

## When to use
[Conditions under which this skill applies]

## Procedure
[Step-by-step commands and verification]

## Pitfalls
[What can go wrong and how to handle it]

## Evidence checklist
[What to log as proof of successful execution]
```

## Example skills

- `check-disk-usage.md` — standard disk-usage check with threshold alerts
- `publish-service.md` — skeleton for publishing an internal service via authenticated tunnel
