---
name: fewer-permission-prompts
description: Scan transcripts for common tool calls and add an allowlist to reduce permission prompts
---

# Fewer Permission Prompts Skill

Analyze your Claude Code session history to find frequently approved commands, then automatically add them to the allowlist so you stop seeing the same prompts repeatedly.

## What this skill does

1. Reads recent Claude Code transcripts from `~/.claude/projects/`
2. Identifies Bash commands and MCP tool calls you've approved multiple times
3. Groups them by tool and command prefix
4. Adds a prioritized `permissions.allow` list to `.claude/settings.json`
5. Reports what was added and why

## How to use

1. Run `/fewer-permission-prompts` after a few working sessions
2. Claude scans your approval history and proposes an allowlist
3. Review the proposed additions (you can remove any you don't want)
4. The settings file is updated — future sessions skip those prompts

## What gets allowlisted

Candidates are commands you've **approved without modification** at least 2–3 times:
- Read-only shell commands: `ls`, `find`, `grep`, `cat`, `git status`, `git log`, `git diff`
- Package manager reads: `npm list`, `pip show`, `cargo metadata`
- Test runners: `npm test`, `pytest`, `go test`
- Common dev tools: `gh pr view`, `curl` (read-only)

## What stays gated

Claude will NOT auto-approve:
- Commands that write, delete, or modify files (`rm`, `mv`, `git push`)
- Network requests that POST or mutate state
- Commands with variable arguments that could be dangerous
- Anything you've denied before

## Output example

```
Added to .claude/settings.json:

{
  "permissions": {
    "allow": [
      "Bash(git status:*)",
      "Bash(git log:*)",
      "Bash(git diff:*)",
      "Bash(npm test:*)",
      "Bash(find . *)",
      "Bash(grep *)"
    ]
  }
}

Skipped (too variable or potentially destructive):
- Bash(git push) — modifies remote state
- Bash(rm *) — destructive
```

## Tips

- Re-run after onboarding to a new project to capture project-specific commands
- Use `.claude/settings.json` (committed) for team-wide allowlists
- Use `.claude/settings.local.json` (gitignored) for personal preferences
- You can manually edit the allowlist at any time — `/update-config` helps with that
