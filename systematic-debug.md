---
name: systematic-debug
description: Debug a problem using systematic root cause analysis — no fixes without investigation first
---

Debug this problem systematically. NO FIXES WITHOUT ROOT CAUSE INVESTIGATION FIRST.

**Problem:** $ARGUMENTS

**Four mandatory phases:**

**Phase 1 — Root Cause Investigation**
- Read error messages completely and carefully
- Reproduce the issue consistently
- Review recent changes that could be related
- Gather diagnostic evidence across system boundaries
- Trace data flow backward to the source

**Phase 2 — Pattern Analysis**
- Locate working examples or reference implementations
- Identify the specific differences between working and broken states
- Understand all dependencies involved

**Phase 3 — Hypothesis & Testing**
- Form one clear hypothesis
- Test with the minimal possible change
- Verify the result before proceeding

**Phase 4 — Implementation**
- Create a failing test first
- Implement a single fix addressing the root cause
- Verify success end-to-end

**Red flags — stop and reassess if:**
- You're proposing a fix before completing investigation
- You've made 3+ fix attempts without resolution (architecture may be the issue)
- You're making multiple simultaneous changes
- You're skipping test verification

Systematic approach: 15–30 min to fix. Random fixes: 2–3 hours of thrashing.
