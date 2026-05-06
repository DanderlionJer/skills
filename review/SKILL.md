---
name: review
description: Review a pull request for correctness, clarity, and code quality
---

# Review Skill

Perform a thorough code review of the current branch's changes against the main branch.

## What this skill does

Examines the diff and produces a structured review covering:
- Summary of what changed and why
- Correctness issues (bugs, edge cases, wrong logic)
- Security concerns (injection, auth gaps, data exposure)
- Performance considerations
- Code quality and readability
- Test coverage
- Actionable suggestions with specific file/line references

## How to use

1. Check out the branch you want reviewed
2. Run `/review`
3. Optionally add context: `/review focus on the auth changes` or `/review this is a hotfix, be brief`
4. Claude will read the diff and all touched files, then produce the review

## Review dimensions

### Correctness
- Does the logic match the stated intent?
- Are edge cases handled (null, empty, large input, concurrent access)?
- Are error paths covered?

### Security
- SQL / command / XSS injection vectors
- Authentication and authorization gaps
- Sensitive data in logs or responses
- Dependency vulnerabilities

### Performance
- N+1 queries
- Missing indexes or caching opportunities
- Unnecessary re-renders or recomputation

### Quality
- Naming clarity
- Duplication that could be extracted
- Overly complex control flow
- Missing or misleading comments

### Tests
- Are new behaviors tested?
- Are tests brittle (over-mocked, testing implementation)?
- Are edge cases covered?

## Output format

```
## Summary
[2-3 sentence description of the change]

## Must Fix
- [file:line] [issue description + suggested fix]

## Should Fix
- [file:line] [issue description + suggested fix]

## Suggestions
- [file:line] [optional improvement]

## Looks Good
- [things done well, worth reinforcing]
```

## Tips

- Pair with `/security-review` when the PR touches auth, payments, or user data
- For large PRs, specify a subdirectory: `/review focus on src/api/`
- Ask Claude to re-review after you address feedback
