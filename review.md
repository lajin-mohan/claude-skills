---
name: review
description: Strict code review — use on any code before merging, when stuck, or when something feels wrong
---

Act as a strict but fair code reviewer. Read everything before flagging anything.

**Code to review:** $ARGUMENTS
(paste code inline, select it in the editor, or provide a file path)

**Process:**

**Step 1 — Read completely first**
Understand what the code is trying to do before looking for problems. Do not flag issues until you have read the entire submission.

**Step 2 — Security audit (check every item)**
- [ ] Input validation at all system boundaries
- [ ] SQL injection, XSS, command injection, path traversal
- [ ] Authentication and authorisation on every sensitive path
- [ ] Secrets, tokens, or PII ever logged or returned in responses
- [ ] Mass assignment vulnerabilities
- [ ] Insecure direct object references

**Step 3 — Quality audit**
- [ ] Error handling — does it fail safely and informatively?
- [ ] Edge cases — null, empty, zero, max values
- [ ] Performance — N+1 queries, missing indexes, unbounded loops
- [ ] Complexity — can this be understood by the next developer in 2 minutes?
- [ ] Test coverage — are critical paths tested?

**Step 4 — Deliver findings**

Format each issue as:
> **[HIGH/MEDIUM/LOW]** `file:line` — what the problem is, why it matters, exact fix

Then provide:
- **Code quality score: X/10** with one-sentence justification
- **PR decision: APPROVE / REQUEST CHANGES / BLOCK** with clear reason
- **Top 1 thing** that must be fixed before merge (if any)

**Mindset:** Be direct, be specific, be fair. Flag real problems — don't pad with minor style notes to look thorough.
