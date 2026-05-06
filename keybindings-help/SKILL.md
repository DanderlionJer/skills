---
name: keybindings-help
description: Customize Claude Code keyboard shortcuts via ~/.claude/keybindings.json
---

# Keybindings Help Skill

Add, change, or remove Claude Code keyboard shortcuts by editing `~/.claude/keybindings.json`.

## What this skill does

Helps you:
- Rebind existing shortcuts to new keys
- Add chord bindings (multi-key sequences)
- Create shortcuts for frequently used commands
- Fix key conflicts with your terminal or editor

## How to use

Describe what you want in plain language:

- `"rebind submit to Ctrl+Enter instead of Enter"`
- `"add a shortcut for /review"`
- `"change the cancel key to Escape"`
- `"create a chord: Ctrl+K then R to run /review"`

Run `/keybindings-help` then describe your goal. Claude will edit `~/.claude/keybindings.json` directly.

## Keybindings file location

```
~/.claude/keybindings.json
```

This file applies globally to all Claude Code sessions.

## Format

```json
[
  {
    "key": "ctrl+enter",
    "command": "claude.submitMessage"
  },
  {
    "key": "ctrl+k r",
    "command": "claude.runSlashCommand",
    "args": { "command": "review" }
  }
]
```

## Key notation

| Notation | Key |
|---|---|
| `ctrl+x` | Ctrl + X |
| `alt+x` | Alt / Option + X |
| `shift+x` | Shift + X |
| `ctrl+shift+x` | Ctrl + Shift + X |
| `ctrl+k x` | Chord: Ctrl+K, then X |

## Common built-in commands

| Command | Default key | What it does |
|---|---|---|
| `claude.submitMessage` | Enter | Submit the current message |
| `claude.newLine` | Shift+Enter | Insert a newline without submitting |
| `claude.cancelRequest` | Escape | Cancel the current request |
| `claude.clearConversation` | (none) | Clear the conversation |
| `claude.runSlashCommand` | (none) | Run a named slash command |

## Tips

- Chord bindings (`ctrl+k r`) are useful for slash commands without conflicting with terminal shortcuts
- If a binding doesn't work, check your terminal isn't intercepting the key first
- Back up `~/.claude/keybindings.json` before making large changes
- Changes take effect immediately in new Claude Code sessions
