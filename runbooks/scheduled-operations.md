# Runbook — Scheduled operations

## Goal

Keep recurring operational work visible, repeatable and low-noise.

## Pattern

Each scheduled job should have:

- a clear trigger;
- an owner/system boundary;
- expected output;
- failure mode;
- delivery channel;
- privacy classification;
- verification method.

## Job categories

| Category | Example output | Noise policy |
|---|---|---|
| Update watchdog | “New version available” or error | Silent on no change |
| Health/security report | Weekly summary | Always report weekly |
| Safe backup | Backup status and path | Report success/failure |
| Memory/context review | Suggested cleanup only | Non-destructive report |
| Retrieval index refresh | Indexed changes or errors | Silent on no change |
| Career/task nudges | One actionable next step | Daily, state-aware |

## Verification checklist

```bash
# Sanitized examples
scheduler list
scheduler run <job-id> --dry-run
scheduler logs <job-id> --last
```

## Public boundary

Do not publish real job IDs if they expose internal routing, raw prompts containing personal data, delivery chat IDs, credentials, private script paths or logs.
