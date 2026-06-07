---
description: Deterministic quality gate — typecheck, lint, test (build is opt-in). Uses the project's own scripts.
argument-hint: "[build | all  — to also run the build]"
---

# /check

Run the project's deterministic quality gate. This is the source of truth for whether
code "passes" — not your judgement. Run real commands, read real output, report
honestly. Never declare success without having run the commands.

Scope: JS/TS projects. If there's no `package.json`, say so and stop.

## Steps

1. **Detect environment.** Read `package.json`. Pick the package manager from the
   lockfile (pnpm/yarn/bun/npm). From `scripts`, find what exists for each intent:
   typecheck (`typecheck`/`type-check`/`tsc`), lint (`lint`/`eslint`),
   test (`test`/`test:unit`), build (`build`). If TypeScript is present but no
   typecheck script exists, use `tsc --noEmit` via the package runner.

2. **Run the core gate, each as a separate command** so failures are isolated:
   **typecheck → lint → test.** Skip any that don't exist and say which were skipped.

3. **Build is opt-in.** `build` often has side effects (writes `dist/`) and is slow,
   so it is **excluded by default**. Run it only when the user calls `/check build` or
   `/check all`, and always **last**.

4. **Report a compact table**: each gate with PASS / FAIL / SKIPPED, and for failures
   the first real error lines (file:line) from actual output. Never paraphrase a
   failure into "looks fine."

5. **Do not fix anything here.** `/check` only reports. If gates fail, summarize what
   broke (file:line) and stop. Fixing a gate regression is a separate `/build fix` —
   that mode repairs the reported failure **without** advancing the plan or touching
   `plan.md` checkboxes, since a lint/type/test regression is not a plan step.

## Notes

- Never substitute a command the project doesn't define — report SKIPPED instead.
- Prefer the project's `test` script over a raw runner call, so runner config is respected.
- Keep output terse: the verdict and the failing lines, nothing else.
