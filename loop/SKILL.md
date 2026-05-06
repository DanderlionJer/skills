---
name: loop
description: Run a prompt or slash command on a recurring interval (e.g. /loop 5m /foo)
---

# Loop Skill

Set up a recurring task that Claude runs automatically on a fixed interval — useful for polling, monitoring, or periodic automation.

## What this skill does

Schedules a prompt or slash command to run repeatedly:
- Every N minutes, hours, or seconds
- Until you stop it or a condition is met
- With output delivered each cycle

## How to use

```
/loop [interval] [command or prompt]
```

**Examples:**
```
/loop 5m /review              # Run /review every 5 minutes
/loop 10m check deploy status # Check deploy status every 10 minutes
/loop 1h run tests            # Run the test suite every hour
/loop 30s poll the build API  # Poll build status every 30 seconds
```

If you omit the interval, it defaults to **10 minutes**.

## Interval format

| Format | Meaning |
|---|---|
| `30s` | 30 seconds |
| `5m` | 5 minutes |
| `1h` | 1 hour |
| `2h30m` | 2 hours and 30 minutes |

## Common use cases

- **Monitor a CI pipeline:** `/loop 2m check if the GitHub Actions run finished`
- **Watch a deployment:** `/loop 5m poll the deploy API and report status`
- **Periodic code checks:** `/loop 30m /security-review`
- **Keep a log:** `/loop 1h summarize new errors in the application logs`

## Stopping a loop

Say "stop the loop" or "cancel the recurring task" at any point. Claude will halt the schedule.

You can also set a stop condition:
```
/loop 1m check if the tests pass, stop when they do
```

## Tips

- Use short intervals (30s–2m) for active monitoring during a deploy
- Use longer intervals (30m–1h) for background housekeeping tasks
- The loop runs in the current session — closing the terminal stops it
- Pair with hooks (`/update-config`) if you want tasks to persist across sessions
