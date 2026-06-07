---
description: Turn a spec.md into a checkbox-tracked plan.md, ending with one self-critique pass. Never executes.
argument-hint: "[slug or path to spec.md]"
---

# /plan

Turn a spec into a concrete, ordered, **trackable** implementation plan. This stage
plans only — it never writes production code.

## Process

1. **Load the spec.** Read `docs/specs/<slug>/spec.md` (resolve the slug from the
   argument, or ask). Read the relevant parts of the codebase it touches so the plan
   is grounded in what exists.

2. **Write the plan** to `docs/specs/<slug>/plan.md`. The step list MUST use
   checkboxes so progress is recorded in the file itself (this is how `/build`
   resumes):

   ```
   ## Steps
   - [ ] 1. <small, independently verifiable unit>
          - files: <paths>
          - acceptance: <how you know it's done>
          - test: first | review   (per the test-policy skill)
   - [ ] 2. ...
   ```

   Order by dependency. Mark steps that can run independently.

3. **Self-critique pass (required, once — not a loop).** Add a `## Critique` section
   and actively look for holes: wrong ordering or hidden dependencies, steps that
   aren't actually verifiable, missed edge cases, places the spec may be wrong against
   the real codebase (flag, don't silently fix), simpler alternatives. Revise the step
   list to address what surfaces.

4. **Finalize.** Add `Status: pending approval` at the top. Tell the user the plan is
   ready and suggest `/build` once approved. Do not execute.

Note: test categorization defers to the **test-policy skill** (single source). If
it's unavailable, the 4-line fallback is: logic→test first, behavior→behavior test,
critical→E2E, presentation→none. Don't restate the full policy here.
