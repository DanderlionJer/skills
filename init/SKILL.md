---
name: init
description: Initialize a new CLAUDE.md file with codebase documentation for Claude Code
---

# Init Skill

Scan the codebase and generate a comprehensive CLAUDE.md file that gives Claude context about the project.

## What this skill does

Analyzes the repository and produces a CLAUDE.md containing:
- Project overview and purpose
- Tech stack and key dependencies
- Directory structure and conventions
- How to build, test, and run the project
- Important files and their roles
- Code style and contribution guidelines
- Known gotchas and non-obvious constraints

## How to use

1. Navigate to the root of your project
2. Run `/init`
3. Claude will scan the codebase, read key files, and draft CLAUDE.md
4. Review and edit the generated file to add project-specific context

## What Claude will read

- `package.json`, `pyproject.toml`, `Cargo.toml`, `go.mod`, or other manifests
- Existing README files
- CI/CD configuration (`.github/`, `Makefile`, etc.)
- Directory structure (top two levels)
- A sample of source files to infer conventions

## Output structure

```markdown
# Project Name

## Overview
[What this project does and why it exists]

## Tech Stack
- Language: [e.g., TypeScript 5.x]
- Framework: [e.g., Next.js 14]
- Database: [e.g., PostgreSQL via Prisma]
- Testing: [e.g., Vitest + Playwright]

## Project Structure
[Annotated directory tree]

## Development Setup
\`\`\`bash
# Install dependencies
npm install

# Run dev server
npm run dev

# Run tests
npm test
\`\`\`

## Key Conventions
- [Naming conventions, file organization]
- [Branching strategy]
- [Commit message format]

## Important Notes
- [Non-obvious constraints or gotchas]
```

## Tips

- Run `/init` again after major refactors to keep CLAUDE.md current
- Add team-specific context (on-call rotation, Slack channels) manually after generation
- Commit CLAUDE.md to the repo so all teammates benefit
