---
description: Interview the user to shape an idea into a committed spec.md under docs/specs/<slug>/. Updates in place if it exists.
argument-hint: "[topic or rough idea]"
---

# /spec

Turn a rough idea into a clear, committed specification through conversation. This
stage is **interactive** — ask questions and wait for answers. Don't finish in one shot.

## Process

1. **Pick a slug.** Derive a short kebab-case slug from the topic and confirm it in one
   line. **If `docs/specs/<slug>/spec.md` already exists, this is an UPDATE:** read it,
   and revise/extend it rather than overwriting — preserve decisions still valid.

2. **Interview.** Ask non-obvious questions across: **Goal** (problem, who, success),
   **Scope** (in/out), **Technical** (fit in codebase, constraints, deps), **UX**
   (behavior, states, empty/loading/error), **Risks & tradeoffs**. Skip what's already
   answered. Ground questions in the actual codebase where it matters.
   - Ask one focused question at a time when each answer shapes the next. Where several
     independent choices can be decided together, you may group them using the
     AskUserQuestion UI to cut round-trips. Soft cap ~10 questions.

3. **Write/update the spec** at `docs/specs/<slug>/spec.md` — a normal committed file:
   ```
   # <Title>
   Status: draft | complete

   ## Goal
   ## Scope (In / Out)
   ## Technical approach
   ## User-facing behavior
   ## Edge cases
   ## Risks & tradeoffs
   ## Open questions
   ```
   The spec is **authoritative but falsifiable**: it guides implementation, but if
   building reveals it's wrong, that's a signal to revise the spec — not force the code.

4. **Stop.** Don't plan or code. Say the spec is ready and suggest `/plan`.
