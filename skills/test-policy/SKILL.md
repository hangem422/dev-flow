---
name: test-policy
description: The authoritative test policy for the dev-flow workflow — when to write tests first, when to test after, and when to skip tests. Use this whenever deciding test strategy during /plan, /build, or /review, or whenever the user asks how something should be tested in a JS/TS project.
---

# Test policy (dev-flow)

This is the **single source of truth** for testing decisions in this workflow.
Commands and the reviewer defer to this file; they carry only a short fallback
summary. When this skill is available, follow it over any inline summary.

## The four categories

Do **not** blanket-require tests. Decide by what kind of code it is:

1. **Logic that can break silently → write the failing test FIRST.**
   Hooks, reducers / state machines, utilities and formatters, form validation,
   API clients, data transforms, parsing, money/date math. These have many input
   combinations and fail quietly, so a red test before the code is the cheapest
   guard. Red → green → refactor.

2. **User-visible behavior → behavior test, after-the-fact is fine.**
   Use the project's component-testing approach (e.g. Testing Library). Test what
   the user observes — rendered states, interactions, the meaningful empty /
   loading / error states — not implementation details. No snapshot spam; a
   snapshot is not a behavior assertion.

3. **One or two flows that must never break → E2E**, if the project has a setup
   (e.g. Playwright). Reserve this for genuinely critical paths (auth, checkout).
   E2E is slow and flaky-prone, so keep the set tiny and high-value.

4. **Pure layout / one-off presentational components → no test.**
   Covered by `/review`. A test here mostly asserts that markup is markup; it
   costs maintenance and catches little.

## Rationale (why this shape)

A blanket "no code without a failing test" rule (the kind heavier toolkits impose)
creates friction on UI work, where much of the value is visual and exploratory and
doesn't decompose cleanly into red-green-refactor. Inverting it — test-first only
where logic can break silently, review elsewhere — keeps the discipline where it
pays and removes it where it just slows you down.

## Edge guidance

- If the project has **no test setup** for a category, note it and proceed; do not
  fabricate a harness mid-task.
- If unsure whether something is "logic" or "presentation," ask: *can this be wrong
  in a way the eye won't catch?* If yes, treat it as logic (category 1).
- Backend/CLI/library JS-TS code simply won't hit category 2 often; that's expected,
  not a gap.

## Fallback summary (the 4 lines commands carry inline)

```
logic that can break silently  → test first
user-visible behavior          → behavior test (after is fine)
critical flow                  → E2E (if set up)
pure presentation              → no test (review covers it)
```
