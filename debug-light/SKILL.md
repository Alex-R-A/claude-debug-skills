---
name: bug-finder-light
description: Fast bug scan for JS/TS. Three passes (basic logic, async/timing, silent failures). Use for quick verification after changes.
---

# Bug Finder Light

Quick but thorough scan for common JS/TS bugs. Use after quick edits or refactoring.

**Three outcomes only:**
- **BUG**: Can prove concrete failure → document
- **QUESTION**: Need domain knowledge → ask
- **SKIP**: Can't prove failure → don't report

## Execution

1. **INITIALIZE**: Create `bugs_YYYY-MM-DD_HH-MM-SS.md` in project root or cwd.
2. **SCAN**: Apply the 3 passes below. Local analysis only, no cross-file tracing.
3. **TRIAGE**: If pattern has `// Not a bug: ...` comment → de-prioritize. Suspicious? → verify. Standard? → skip.
4. **REPORT**: Log findings to bugs file.

## Passes

| Pass | Category | Look for |
|------|----------|----------|
| 1 | Basic logic | off-by-one, array bounds, null checks, boolean errors, ref vs value, unhandled promises |
| 4 | Async/Timing | stale closures, missing await, forEach with async, promise chain errors, shared state across callbacks |
| 5 | Silent failures | swallowed errors, bad defaults, error handlers that corrupt state |

## Bug Format

```markdown
### Bug #[N]: [One-line summary]
**Location:** `file.ts:123` • **Severity:** [Critical/High/Medium/Low]
**The Bug:** [What's wrong, what breaks]
**Verification:** Trace Analysis
```

## Available Tools

eslint, oxlint, biome, tsc, ast-grep, semgrep

## Rules

- Report concrete failures only, no vague concerns
- Local analysis, no cross-file tracing
- Don't fix bugs, just report
