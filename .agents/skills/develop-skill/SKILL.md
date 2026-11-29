---
name: develop-skill
description: Deliver an OpenSpec change through technical design review, child worktree setup, test-first implementation, and authorized dev or test deployment.
---

Locate the primary control checkout using the workspace repository inventory. In this workspace, `git rev-parse --path-format=absolute --git-common-dir` returns the primary checkout's `.git` directory even when invoked from a linked control worktree. Run that command from the control checkout or worktree.

Read and follow `repositories/develop-skill/SKILL.md` from the primary control checkout. Resolve its references relative to that child skill. If the checkout is missing, report its inventory entry and the missing path.
