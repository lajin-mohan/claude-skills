---
name: changelog
description: Generate a customer-friendly changelog from git commit history
---

Scan git history and transform technical commits into a clean, customer-friendly changelog.

**Scope:** $ARGUMENTS
(e.g. "since last release", "between March 1 and March 15", "last 30 commits")

**Process:**
1. Scan git log for the specified range
2. Categorize changes: New Features / Improvements / Bug Fixes / Removals
3. Convert technical commit language into clear customer-facing descriptions
4. Filter out internal-only commits (refactoring, CI changes, test updates)
5. Format professionally with version header and date

**Output format:**
```
## [Version] — YYYY-MM-DD

### New Features
- ...

### Improvements
- ...

### Bug Fixes
- ...
```

Do not include: internal refactors, dependency bumps, test-only changes, or developer tooling commits unless they affect users.
