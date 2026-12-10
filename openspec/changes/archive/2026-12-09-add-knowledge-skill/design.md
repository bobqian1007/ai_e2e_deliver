## Context

The workspace already has business, product, and technology indexes. Its Codex entry points resolve canonical skills through the primary control checkout.

## Decisions

- Use an instruction-only skill. Classification and evidence review require judgment from the agent and depend on the target workspace's sources.
- Keep a canonical `SKILL.md` in a separate Git repository. The control entry point resolves it from the primary checkout and supplies the owning worktree for documentation edits.
- Preserve the existing knowledge paths and source links, adding clear routing guidance and separating repeated delivery rules from the product capability summary.
