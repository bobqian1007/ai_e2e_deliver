---
name: ai-e2e-skill
description: Run an OpenSpec delivery request through planning, development, verification, and requester handoff in this workspace.
---

Run `git rev-parse --path-format=absolute --git-common-dir` from the control checkout or linked worktree. The parent of the returned `.git` directory is the primary control checkout.

Read and follow `repositories/ai-e2e-skill/SKILL.md` from that primary checkout. Read workflow rules and write OpenSpec artifacts in the worktree that owns the change. If the skill checkout is missing, consult `repositories/index.md` and report the missing checkout or install it from its approved source when available.
