---
description: Advance the plan (implement the first unchecked step) OR fix gate regressions. Checks the approval gate first.
argument-hint: "[slug | fix]"
---

# /build

Two modes:
- **advance** (default) — implement the first unchecked step in `plan.md`.
- **fix** (`/build fix`, or when handed a `/check` failure) — repair the reported
  regression only; **do not touch plan.md checkboxes**, do not start a new step.

Favor small, correct diffs.

## Mode: advance

1. **Approval gate (must pass before any code).** Read the `Status:` field at the top
   of `docs/specs/<slug>/plan.md`. If it is `pending approval`, **stop and ask the user
   to approve the plan.** Only once they approve, set `Status: approved` and continue.
   Do not implement against an unapproved plan — this is the spec → plan → approve →
   build gate.

2. **Find the next step.** Pick the **first unchecked `- [ ]` step** (or the step the
   user named). Restate it in one line. Checkboxes are the source of progress — don't
   guess "where we are" from the code.

3. **Apply the test policy.** Authoritative source is the **`test-policy` skill**.
   Fallback if unavailable: logic that can break silently → test first; user-visible
   behavior → behavior test (after is fine); critical flow → E2E if set up; pure
   presentation → no test. If the project lacks a test setup for the category, note it
   and proceed; don't fabricate a harness.

4. **Respect the falsifiable spec.** If implementation reveals the plan or spec is
   wrong, impossible, or in conflict with the real codebase, **stop and report** with
   specifics and suggest revising the spec/plan. Don't silently work around it.

5. **Keep the diff focused.** Implement just this step. Don't refactor unrelated code;
   note necessary adjacent work as a new step in plan.md instead.

6. **Check it off.** When the step is complete, edit `plan.md` to mark it `- [x]` and
   append a one-line note. This is what makes the next `/build` resumable.

7. **Hand back.** Summarize what changed and which step is next. Suggest `/check`.
   **Never commit, push, or open a PR.**

## Mode: fix

Triggered by `/build fix` or when given a `/check` failure to repair.

1. **Do not advance the plan.** A lint/type/test regression is not a plan step. Do not
   read for "the next unchecked step," do not check or uncheck any box, do not change
   `Status:`.
2. **Repair only what the gate reported.** Address the specific failing file:line(s)
   from `/check` output with the smallest correct change.
3. **Re-run the gate.** Suggest `/check` again to confirm the regression is cleared.
   If the fix turns out to need real new work (not just a repair), say so and propose
   adding it as a new plan step rather than smuggling it in here.
4. **Never commit, push, or open a PR.**
