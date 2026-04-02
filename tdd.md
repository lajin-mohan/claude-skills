---
name: tdd
description: Build a feature using strict test-driven development — no production code without a failing test first
---

Build this using strict TDD. NO PRODUCTION CODE WITHOUT A FAILING TEST FIRST.

**Feature:** $ARGUMENTS

**The Red-Green-Refactor cycle — follow it exactly:**

**RED:** Write one minimal test for the desired behavior. Run it. Confirm it fails for the right reason.

**GREEN:** Write the simplest code that makes the test pass. Nothing more. Run tests — confirm pass without breaking others.

**REFACTOR:** Clean up code while staying green. Remove duplication, improve names, extract helpers.

**If you wrote code before tests:** delete it completely. Don't keep it as "reference" — that defeats the point.

**Common excuses to ignore:**
- "It's too simple to test" → simple code breaks; the test takes 30 seconds
- "I'll add tests after" → a test written after code passes immediately and proves nothing
- "Manual testing is enough" → not repeatable, not systematic

**Done when:**
- Every function/method has at least one test
- Each test was observed failing before implementation
- All tests pass cleanly
- No mocks replacing real behaviour unnecessarily
