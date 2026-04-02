---
name: plan
description: Write a detailed, step-by-step implementation plan for a feature or task
---

Write a detailed implementation plan for the following feature or task.

**Feature:** $ARGUMENTS

**Rules:**
- Every step must be 2–5 minutes of work
- No placeholders, no "TBD" — every step has actual code, exact file paths, specific commands
- Map files and responsibilities before defining tasks
- Follow TDD: write failing test → verify failure → implement → verify success → commit
- Each task specifies exact files changed, complete code blocks, and test commands with expected output

**Plan header (required):**
```
# [Feature Name] Implementation Plan
Goal: [One sentence]
Architecture: [2-3 sentences]
Tech Stack: [Key technologies]
```

**Save plan to:** `docs/plans/YYYY-MM-DD-<feature-name>.md`

**Quality checks before finishing:**
1. Every requirement maps to a task
2. No vague language anywhere
3. Function names and signatures are consistent across tasks

After the plan is written, offer two execution options:
- **Subagent-driven** (recommended for complex work) — fresh context per task with reviews
- **Inline execution** — run tasks sequentially in this session
