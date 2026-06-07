# Dev Workflow (JS/TS)

A lightweight development workflow for **JavaScript/TypeScript projects**. It is
**agnostic to your test runner and framework** (Jest or Vitest, React or otherwise),
but it is *not* language-agnostic: detection and the test policy assume the
JS/TS ecosystem. On Python/Go/Rust projects, `/check` will find nothing to run.

What is fixed is the *workflow philosophy* below. What is detected is the
JS/TS-specific tooling (package manager, scripts, runner).

## Environment detection (within JS/TS — never hardcode the runner)

Before running or generating any tooling command, read `package.json` and detect:

- **Package manager** — `pnpm-lock.yaml`→pnpm, `yarn.lock`→yarn, `bun.lockb`→bun,
  else npm. Use the detected runner for every command.
- **Available scripts** — only run scripts that exist in `scripts`, mapped by intent:
  typecheck (`typecheck`/`type-check`/`tsc`), lint (`lint`/`eslint`),
  test (`test`/`test:unit`), build (`build`). If TypeScript is present but no
  typecheck script exists, use `tsc --noEmit` via the package runner.
- **Framework** — inferred from dependencies, used only to pick the testing approach.

If a script is missing, skip it and say so — never invent or substitute commands.
If `package.json` is absent, report that this workflow targets JS/TS and stop.

## Test policy

The authoritative policy is the **`test-policy` skill** (bundled with this plugin, so
it travels with the install). This file does not hold a competing copy — the skill is
the single source. The short version, for human reference:

- **Logic that can break silently** (hooks, reducers, utils, validation, clients,
  transforms) → **test first.**
- **User-visible behavior** → behavior test (Testing Library style), after is fine.
- **Critical flow** → **E2E** if the project has a setup.
- **Pure presentation** → **no test**; covered by review.

## Stages (run by hand, one at a time)

1. `/spec`   — interview to a committed `docs/specs/<slug>/spec.md`
2. `/plan`   — spec → `plan.md` with a checkbox step list, ending in one self-critique
3. `/build`  — checks the approval gate, implements the first unchecked step, checks it off
            (`/build fix` repairs a `/check` regression without advancing the plan)
4. `/check`  — deterministic gate: typecheck/lint/test (build is opt-in, see command)
5. `/review` — read-only advisory review via the reviewer agent; you read and decide
6. `/commit` — conventional-commit draft; manual only

## State lives in plan.md (so work is resumable)

`plan.md` is the single record of progress. Steps are checkboxes: `- [ ]` pending,
`- [x]` done. `/build` finds the first unchecked step and checks it off when finished.
Never infer "where we are" by reverse-engineering the code — read the checkboxes.

## Hard rules

- **Never auto-commit, push, or open a PR.** Those are explicit human gestures.
- **The deterministic gate (`/check`) is the source of truth for "passing"**, not any
  LLM judgement. Run real commands and read real output; never self-declare a pass.
- **The reviewer is advisory, not a gate.** It reports; the human decides. No auto-loop.
- **A spec is authoritative but falsifiable.** If implementation reveals the spec is
  wrong or impossible against the real codebase, stop and report — do not force it.
- Specs and plans are normal committed Markdown under `docs/specs/<slug>/`. No hidden
  workspace, no event logs, no state machines.
