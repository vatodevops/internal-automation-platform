# Workflow — Source to decision/action loop

## Purpose

Avoid collecting summaries that never change the system.

## Flow

```text
source -> extract/transcribe -> store raw artifact -> source note -> fit judgement -> action decision -> runbook/wiki/script/none
```

## Decision outputs

| Decision | Meaning |
|---|---|
| No action | Interesting but not useful now |
| Note only | Worth keeping as reference |
| Workflow note | Reusable procedure discovered |
| Script/MVP | Cheap safe implementation exists |
| Cron candidate | Recurring check or report is useful |
| Wiki decision/concept | Durable architecture or operating principle changed |

## Evidence standard

A source is not “done” until it has a verdict and a next state. If it produces code, scripts, reports or media, verify the artifact exists and store heavy outputs outside the note vault.
