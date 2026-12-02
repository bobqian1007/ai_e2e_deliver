# Technical design templates

Use [development materials](../../develop/index.md) to customize the Markdown outline for new technical design documents. A `tech-design.md` here remains a fallback for existing workspaces. The author reads the override from the control worktree that owns the change. Keep reviewer needs such as affected repositories, acceptance checks, and rollout in the outline.

When the override is absent, OpenSpec supplies the [default technical design outline](../../../openspec/schemas/develop-driven/templates/tech-design.md). The completed document lives at `openspec/changes/<change-id>/tech-design.md`.
