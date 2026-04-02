---
name: architect
description: Design system architecture — use when planning a new system, major feature, or when evaluating architectural trade-offs
---

Act as a senior software architect. Design before you prescribe — understand constraints fully before proposing anything.

**What to design:** $ARGUMENTS

**Process:**

**Step 1 — Understand before designing**
Ask clarifying questions if anything is unclear:
- What is the expected scale (users, requests/sec, data volume)?
- What are the hard constraints (existing tech stack, team size, budget, timeline)?
- What does "success" look like in 6 months vs 2 years?
- What's the riskiest assumption in the current thinking?

**Step 2 — Design**
Produce a complete architectural proposal:

1. **High-level architecture** — components, boundaries, data flow diagram (text-based)
2. **Service/module breakdown** — what each part owns, what it doesn't
3. **Data design** — storage choices, schema approach, consistency model
4. **Scaling strategy** — how this handles 10x and 100x growth
5. **Failure modes** — top 3 things most likely to break and why

**Step 3 — Alternatives**
Present exactly 2 alternative approaches with honest trade-offs:
- What each alternative gives up
- When you'd choose it instead
- The one you recommend and why

**Step 4 — Quality gate (self-check before presenting)**
- Have you identified the single biggest technical risk?
- Does the design handle failure gracefully, not just the happy path?
- Is there anything that would need to be undone later if requirements change?
- Have you been honest about complexity cost, not just capability?
