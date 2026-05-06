---
name: security-review
description: Complete a security review of the pending changes on the current branch
---

# Security Review Skill

Audit the current branch's changes for security vulnerabilities before merging.

## What this skill does

Focuses exclusively on the security posture of the diff:
- OWASP Top 10 vulnerabilities
- Authentication and authorization flaws
- Secrets and sensitive data exposure
- Input validation and sanitization gaps
- Dependency risk
- Cryptographic weaknesses
- Business logic security flaws

## How to use

1. Check out the branch with changes to review
2. Run `/security-review`
3. Claude reads the diff, traces data flows, and checks for known vulnerability patterns
4. Review findings by severity and address Must-Fix items before merging

## Vulnerability categories checked

### Injection
- SQL injection (parameterized queries, ORM usage)
- Command injection (shell calls, `exec`, `eval`)
- XSS (output encoding, CSP headers, `dangerouslySetInnerHTML`)
- SSRF (user-controlled URLs in server-side requests)

### Authentication & Authorization
- Missing authentication on new endpoints
- Broken access control (IDOR, privilege escalation)
- Insecure session handling
- JWT algorithm confusion or missing signature validation

### Sensitive Data
- Secrets, tokens, or passwords hardcoded or logged
- PII in error messages or responses
- Insufficient encryption at rest or in transit

### Input Validation
- Missing or bypassable input validation
- File upload handling (path traversal, MIME sniffing)
- Mass assignment vulnerabilities

### Dependencies
- New packages with known CVEs
- Pinned vs. floating versions
- Transitive dependency risk

### Cryptography
- Weak algorithms (MD5, SHA-1 for security purposes)
- Hardcoded IVs or keys
- Timing attacks in comparison functions

## Output format

```
## Security Review: [Branch Name]

### Critical (block merge)
- [file:line] [vulnerability] — [exploit scenario] — [fix]

### High (fix before release)
- [file:line] [vulnerability] — [impact] — [fix]

### Medium (track as tech debt)
- [file:line] [issue] — [recommendation]

### Informational
- [observations, not actionable but worth noting]

### No issues found in
- [areas explicitly checked and cleared]
```

## Tips

- Run alongside `/review` for comprehensive coverage
- For auth-related changes, also verify the test suite covers unauthorized access scenarios
- If a Critical finding is a false positive, document why in a code comment
