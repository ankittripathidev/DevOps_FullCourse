# Day 06 – GitHub Actions: Scheduled Workflows (Cron)

## 1. Goal

Use scheduled workflows to automatically execute GitHub Actions jobs at specific times using Cron expressions.

**Workflow:** `schedule-demo.yml`  
**File Path:** `.github/workflows/schedule-demo.yml`  
**Trigger:** `schedule`

---

## 2. Complete `schedule-demo.yml`

```yaml
# ==========================================================
# Goal: Run GitHub Actions Workflow on a Schedule (Cron)
# ==========================================================

# Workflow Name
name: Schedule-Demo

# Workflow Triggers
on:
  schedule:
    # Runs at minute 0 of every hour.
    - cron: '0 * * * *'

# Jobs
jobs:
  say-hello:
    runs-on: ubuntu-latest

    steps:
      - name: Hello
        run: echo "Hello! Scheduled workflow is running."
```

---

## 3. Cron Expression Format

Cron uses five fields to define the schedule.

```text
┬ ┬ ┬ ┬ ┬
│ │ │ │ └── Day of week (0-7)
│ │ │ └──── Month (1-12)
│ │ └────── Day of month (1-31)
│ └──────── Hour (0-23)
└────────── Minute (0-59)
```

### Cron Examples

| Cron Expression | Schedule |
|---|---|
| `* * * * *` | Every minute |
| `*/5 * * * *` | Every 5 minutes |
| `*/15 * * * *` | Every 15 minutes |
| `0 * * * *` | Every hour |
| `0 */2 * * *` | Every 2 hours |
| `0 9 * * *` | Every day at 09:00 UTC |
| `0 0 * * *` | Every day at midnight UTC |
| `0 9 * * 1` | Every Monday at 09:00 UTC |
| `0 9 * * 1-5` | Monday to Friday at 09:00 UTC |
| `0 0 1 * *` | First day of every month at midnight UTC |

---

## 4. GitHub Actions Schedule Syntax

```yaml
on:
  schedule:
    - cron: '0 * * * *'
```

- `schedule` triggers the workflow automatically.
- `cron` defines when the workflow should run.
- Cron schedules use UTC timezone.
- Scheduled workflows run from the default branch.
- The workflow file must exist on the default branch.

---

