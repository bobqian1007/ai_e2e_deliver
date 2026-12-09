# Technical design

[Proposal](proposal.md) · [Specification](specs/workspace-knowledge-maintenance/spec.md) · [Design](design.md)

| Repository | Base | Worktree or checkout | Responsibility |
| --- | --- | --- | --- |
| Control | `main` at `5a215b90b68550587c82d9c94d6eeb9c550d9061` | `sdd/add-knowledge-skill` at sibling `ai_coding_e2e-worktrees/add-knowledge-skill/` | Entry point, inventory, and knowledge indexes |
| Knowledge skill | New repository | `main` at `repositories/knowledge-skill/` relative to the primary control checkout | Canonical instructions and independent distribution |

The entry point resolves the primary checkout with Git and delegates to the canonical skill. The current control worktree supplies the knowledge files. Review is read-only unless improvement is requested. Apply the same classification to human-facing and machine-consumed offerings.

Verify frontmatter, linked-worktree resolution, and local Markdown links. Walk through insurance and headless logistics and apply the instructions to the current indexes. Installation consists of the canonical checkout and the tracked entry point. Revert the control edits to roll back discovery and index changes.
