---
description: Draft a conventional-commit message from the current changes and commit. Manual only — never pushes.
---

# /commit

Draft a Conventional Commit and create the commit. This is an explicit human gesture:
it commits only what's intended, and it **never pushes or opens a PR**.

## Process

1. **Inspect changes.** Run `git status` and `git diff` (staged and unstaged). If
   nothing is staged, show the unstaged changes and ask what to include — never blindly
   `git add -A`.

2. **Branch safety check.** Report the current branch in one line. If it's a protected
   branch (`main`, `master`, `develop`, `release/*`), warn lightly that the commit will
   land directly on it and confirm the user wants that rather than a feature branch.
   Don't block — just surface it.

3. **Suggest a split if warranted.** If the changes cover unrelated concerns, propose
   splitting into multiple commits.

4. **Draft the message** in Conventional Commit form:
   ```
   type(scope): subject

   body — what and why, not how. Wrap at ~72 cols.
   ```
   - `type`: feat, fix, refactor, test, docs, chore, perf, build, ci
   - Subject: English, imperative, lowercase, no trailing period.
   - Body language follows the user's preference (Korean is fine).

5. **Confirm, then commit.** Show the message and file list, ask for a yes, then commit.
   Do not add a `Co-Authored-By` trailer. Do not push.

6. After committing, stop. A PR is a separate explicit step the user triggers.
