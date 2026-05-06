---
name: simplify
description: Review recently changed code for reuse, quality, and efficiency, then fix issues found
---

# Simplify Skill

Audit code that was just written or changed and refactor it to be simpler, clearer, and more idiomatic — without changing behavior.

## What this skill does

Looks at the current diff (or specified files) and:
- Removes unnecessary abstractions or indirection
- Eliminates duplication using existing utilities
- Simplifies control flow (early returns, guard clauses)
- Replaces verbose patterns with idiomatic language features
- Removes dead code and unused variables
- Tightens naming
- Applies changes directly to the files

## How to use

1. After writing code, run `/simplify`
2. Optionally target specific files: `/simplify src/api/users.ts`
3. Claude reads the recent changes, finds simplification opportunities, and edits the files
4. Review the diff before committing

## What counts as a simplification

**Yes — simplify:**
- Three similar blocks → one function with a parameter
- `if x == true` → `if x`
- Manual null check when the language has `?.` or `??`
- Inline a one-line helper that's only called once
- Replace a loop with a `map` / `filter` / `reduce`
- Remove a comment that just restates the code

**No — do not change:**
- Behavior (even subtle edge cases)
- Public API signatures
- Performance-critical sections unless measurably faster
- Code that's intentionally verbose for readability in complex domains

## Output

Claude edits files in place. If no simplifications are warranted, it says so explicitly rather than making cosmetic changes.

## Example

**Before:**
```python
def get_user_name(user):
    if user is not None:
        if user.name is not None:
            return user.name
        else:
            return "Anonymous"
    else:
        return "Anonymous"
```

**After:**
```python
def get_user_name(user):
    return user.name if user and user.name else "Anonymous"
```

## Tips

- Run after completing a feature, not after every small edit
- If you disagree with a simplification, revert that specific change and tell Claude why — it will remember the preference
- Pair with a linter/formatter pass for maximum effect
