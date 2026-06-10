---
description: Run a read-only advisory code review of the current diff via the code-reviewer subagent. You read the report and decide.
argument-hint: "[optional: path or slug to scope the review]"
---

# /review

Get an advisory, read-only review of the current work. The reviewer **advises; it does
not gate.** Nothing auto-loops on its output — you read the report and decide what to fix.

## Process

1. Determine scope: by default the current diff (staged + unstaged) against the base
   branch; if the user passed a path or slug, scope to that.

2. **Dispatch the `code-reviewer` subagent** to review that scope. Pass it the scope and,
   if present, the relevant `dev-flow/<slug>/` spec and plan so it can judge against
   intent. The reviewer has no write tools — it returns a severity-rated report only.

3. Present the reviewer's report verbatim. Do **not** start editing code in response.
   If the user then wants fixes, that's a separate `/build`; remind them only if useful.

This stage is the read-before-you-commit checkpoint — a checkpoint for the human, not
an automated approval. Pair it with `/commit`, which never pushes on its own.
