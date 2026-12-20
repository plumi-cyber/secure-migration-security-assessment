# Audit Log Method

Every sorting decision that needed approval, review or justification was recorded in an audit log kept on the drive. The log itself is not published, because it contains real paths and references to correspondence. This document describes how it worked.

## Entry format

```
[YYYY-MM-DD] [LOCATION] | description | action taken | status
```

## Status values

| Status | Meaning |
|---|---|
| `OPEN` | Issue identified, decision pending |
| `OPEN, BLOCKER` | Work in that area stops until the supervisor responds |
| `RESOLVED [date]` | The condition on the drive has been corrected. The entry stays for traceability. |

## What gets logged

- Personal information about people not linked to a known data owner
- Folders whose labels point to legal proceedings or other privileged material
- Folders that may be duplicates of each other
- Any sorting decision that goes beyond the supervisor's explicit instructions
- Any folder moved on the strength of its label alone, without opening it

## When an entry closes

An entry closes when the condition on the drive is corrected, not when a decision is made about it.

- A duplicate folder stays `OPEN` until it is actually deleted.
- A file awaiting review stays `OPEN` until the supervisor confirms where it goes.

## Authorization

Actions fell into three tiers:

| Tier | Who can act |
|---|---|
| 1 | The analyst, without asking (for example, moving a file whose owner is clear) |
| 2 | The analyst, after the supervisor confirms (for example, a backup file whose name carried only initials: the likely owner was a guess, so it waited until the supervisor confirmed the owner and where to file it) |
| 3 | The analyst, only with the supervisor's written authorization (for example, any deletion) |

## Record integrity

Entries are never rewritten to look better. When a decision changed how a finding was handled, the decision was recorded as the resolution and the original entry stayed as written.

## From log to report

`scripts/risk_assessment.sh` reads the log, assigns each entry a severity and produces a ranked report with open and resolved counts.
