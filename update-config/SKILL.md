---
name: update-config
description: Configure Claude Code settings.json — permissions, hooks, env vars, and automated behaviors
---

# Update Config Skill

Modify Claude Code's `settings.json` or `settings.local.json` to configure permissions, hooks, environment variables, and automated behaviors.

## What this skill does

Handles any change to Claude Code configuration:
- **Permissions** — allow or deny specific tools/commands without prompting
- **Hooks** — run shell commands automatically before/after Claude actions
- **Environment variables** — inject env vars into Claude's session
- **Model and theme** — switch active model or UI theme
- **MCP servers** — register Model Context Protocol server connections

## How to use

Describe what you want in plain language:

- `"allow npm commands without prompting"`
- `"from now on, run prettier after every file edit"`
- `"set DEBUG=true in my environment"`
- `"whenever Claude stops, show a desktop notification"`
- `"add permission for gh CLI to project settings"`

Claude will locate the right settings file, show you the exact change, and apply it.

## Settings file locations

| Scope | Path | Use when |
|---|---|---|
| Project | `.claude/settings.json` | Shared with the team via git |
| Project local | `.claude/settings.local.json` | Personal overrides, not committed |
| User global | `~/.claude/settings.json` | Applies to all projects |

## Common configuration examples

### Allow a command without prompting
```json
{
  "permissions": {
    "allow": ["Bash(npm:*)", "Bash(gh:*)"]
  }
}
```

### Hook: run linter after every file edit
```json
{
  "hooks": {
    "PostToolUse": [{
      "matcher": "Edit|Write",
      "hooks": [{ "type": "command", "command": "npm run lint --fix" }]
    }]
  }
}
```

### Hook: desktop notification when Claude stops
```json
{
  "hooks": {
    "Stop": [{
      "hooks": [{ "type": "command", "command": "notify-send 'Claude finished'" }]
    }]
  }
}
```

### Environment variable
```json
{
  "env": {
    "DEBUG": "true",
    "NODE_ENV": "development"
  }
}
```

## Hook event types

| Event | Fires when |
|---|---|
| `PreToolUse` | Before Claude calls any tool |
| `PostToolUse` | After a tool call completes |
| `Stop` | When Claude finishes a response turn |
| `Notification` | When Claude sends a notification |

## Tips

- Automated behaviors ("from now on...", "whenever X") require hooks — memory alone won't make Claude do things automatically
- Use project `settings.json` for team-wide rules; use `settings.local.json` for personal preferences
- Run `/update-config` and describe your goal; Claude will handle the JSON editing
