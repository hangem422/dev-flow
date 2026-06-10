# dev-flow

A lightweight development workflow for **JavaScript/TypeScript projects**,
built for Claude Code.

Distilled from heavier multi-agent toolkits down to what pays off for a solo
developer: a clear stage pipeline, a spec that lives in the repo, a **deterministic**
quality gate, an **advisory** (not auto-looping) reviewer, and a hard rule against
auto-committing.

## Scope (read this first)

This is **framework- and runner-agnostic, not language-agnostic.** It targets the
JS/TS ecosystem: detection reads `package.json`, so it works across Jest/Vitest,
npm/pnpm/yarn/bun, with or without TypeScript, React or otherwise. On a Python/Go/Rust
project there is nothing for `/check` to run — that's out of scope by design, not a bug.

## Philosophy

- **Detect, don't hardcode** — runner, framework, and package manager come from
  `package.json` at runtime. Nothing JS-tool-specific is baked in.
- **The toolchain decides "passing", not an LLM** — `/check` runs the project's real
  typecheck/lint/test and reports actual output.
- **The reviewer advises; the human decides** — no automatic verdict loops.
- **No auto-commit** — commit, push, and PR are always explicit human gestures.
- **The spec is authoritative but falsifiable** — if the code disagrees with the spec,
  revise the spec, don't force the code.

## Stages

| Command   | What it does                                                            |
| --------- | ----------------------------------------------------------------------- |
| `/spec`   | Interview an idea into a committed `dev-flow/<slug>/spec.md` (updates in place). |
| `/plan`   | Turn the spec into a **checkbox** `plan.md`, ending with one self-critique pass. |
| `/build`  | Checks the plan's approval gate, then implements the first unchecked step and checks it off. `/build fix` repairs a `/check` regression without advancing the plan. |
| `/check`  | Deterministic gate: typecheck/lint/test (build opt-in: `/check build`). Failures hand off to `/build fix`. |
| `/review` | Read-only advisory review via the `code-reviewer` agent. You read and decide.|
| `/commit` | Draft a Conventional Commit and commit. Manual; warns on protected branches; never pushes. |

Run them by hand, one at a time. There is deliberately no `/autopilot` conductor —
add one only after the manual flow has proven itself, if ever.

## State & resumability

Progress lives in `plan.md` as checkboxes (`- [ ]` / `- [x]`). `/build` reads the first
unchecked step and checks it off when done, so you can stop mid-feature and resume days
later without reverse-engineering the code to find your place.

## Test policy: single source of truth

The full policy lives **only** in the bundled `test-policy` skill
(`skills/test-policy/SKILL.md`), which travels with the plugin on install. Commands
and the reviewer defer to it and carry just a 4-line fallback for when it isn't
loaded. In short: logic that can break silently → test first; user-visible behavior →
behavior test; critical flow → E2E; pure presentation → review, no test. Edit it in
one place — the skill.

## Install

Local testing, from this directory:

```
/plugin marketplace add ./
/plugin install dev-flow@hant-plugins
```

Or push to GitHub and install anywhere (the per-environment pattern):

```
/plugin marketplace add hangem422/dev-flow
/plugin install dev-flow@hant-plugins
```

After installing, run `/reload-plugins` (or restart Claude Code) so the **agents**
register. Commands and skills surface immediately on install; agents only after the
reload — until then `/review` fails with "agent not found".

Everything is namespaced under `dev-flow:`. The review stage involves two **different**
names, which is easy to mix up:

- **`dev-flow:review`** — the *command* you run (typed as `/review`).
- **`dev-flow:code-reviewer`** — the read-only *agent* that command dispatches.

You only ever type `/review`; the `code-reviewer` agent name surfaces only if you
dispatch it directly as a subagent.

## Project setup (optional)

Nothing needs to be copied into your projects — the commands, reviewer, and
`test-policy` skill all ship with the plugin and load on install. The workflow's
philosophy is documented in [`docs/PHILOSOPHY.md`](docs/PHILOSOPHY.md) for readers; it
is reference material, not loaded as context and not required for the commands to work.
(A `CLAUDE.md` at the plugin root would *not* be loaded on install anyway — that's why
shipped context lives in the `test-policy` skill instead.)

## Before you publish

1. Replace `YOUR_GITHUB_USERNAME` in `.claude-plugin/plugin.json` and
   `.claude-plugin/marketplace.json`.
2. Validate against your Claude Code version. Note that both `.` and `./` resolve to
   the **marketplace** manifest, so point at the plugin manifest path explicitly to
   validate the plugin itself:
   - `claude plugin validate ./` — marketplace manifest.
   - `claude plugin validate ./.claude-plugin/plugin.json` — plugin manifest plus
     command/agent/skill frontmatter. Add `--strict` to fail on warnings.

## License

MIT
