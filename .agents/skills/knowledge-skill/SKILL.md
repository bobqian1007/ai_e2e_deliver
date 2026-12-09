---
name: knowledge-skill
description: Audit or improve the workspace knowledge base by checking business rules, product platforms and external interfaces, and technology design and engineering conventions.
---

From the control repository, use `git rev-parse --path-format=absolute --git-common-dir` to locate the shared Git directory. Its parent is the primary control checkout, including from a linked control worktree.

Read and follow `repositories/knowledge-skill/SKILL.md` in the primary control checkout. Review or edit the knowledge files in the control worktree that owns the request. If the skill checkout is missing, report its expected location and source from the [repository inventory](../../../repositories/index.md).
