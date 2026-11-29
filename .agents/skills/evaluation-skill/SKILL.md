---
name: evaluation-skill
description: Benchmark an OpenSpec agent or algorithm change. Replay captured production traffic against baseline and candidate in a test environment, include supplemental local datasets, and report regressions.
---

From the control repository, use `git rev-parse --path-format=absolute --git-common-dir` to locate the shared Git directory. Its parent is the primary control checkout, including from a linked control worktree.

Read and follow `repositories/evaluation-skill/SKILL.md` from the primary control checkout. Resolve sibling skill links relative to that file and use the current change’s owning control worktree for OpenSpec artifacts and technology knowledge. If a checkout is missing, report its path and source from the [repository inventory](../../../repositories/index.md).
