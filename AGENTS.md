# ai_e2e_deliver workspace

This control workspace is the starting point for a plugin-based AI software delivery solution. The current scope covers workspace setup, spec-driven development (SDD) with OpenSpec, development, and change verification. The delivery automator coordinates SDD execution. An operations skill is a later addition. The intended users are engineers coordinating AI-assisted delivery. See [the product index](knowledge/product/index.md) for the current scope and open decisions.

## Workspace map

- Start at [the knowledge index](knowledge/index.md) for business, product, and technology context.
- Use [the repository inventory](repositories/index.md) to locate primary checkouts and source repositories. Update the inventory when checkout paths, branches, or integration status change.
- Discover repository-scoped Agent Skills through `.agents/skills/<skill-name>/SKILL.md`.
- Keep OpenSpec configuration, specifications, and change history under `openspec/`.
- Use `runtime/` for disposable artifacts.

## Control repository

- The workspace root is the control repository. Its default branch is `main`. Its remote is 待补充.
- Put each control worktree under the sibling `../ai_coding_e2e-worktrees/<change-id>/` directory, relative to the primary control checkout. Use `sdd/<change-id>` for control branches.
- The control repository tracks `repositories/index.md`. Each child repository manages its own checkout. Inventory checkout paths resolve from the primary control checkout, including during analysis from a linked control worktree.

## Knowledge lookup

1. Read [the knowledge index](knowledge/index.md), then the relevant business, product, or technology index.
2. Search the selected dimension with a targeted query such as `rg -n "<term>" knowledge/technology` and read the source documents.
3. For technical questions, inspect the relevant primary code checkout through the inventory. State discrepancies between documentation and code.
4. Cite workspace-relative source paths and distinguish documented facts, code-derived inference, and unknowns. Mark gaps as 待补充 and name the source that can resolve them when known.
5. Update the relevant index when durable knowledge changes.

## SDD and multi-repository changes

OpenSpec is the default SDD provider. Discover its generated workflows under `.agents/skills/openspec-*/SKILL.md`. Refresh them with `openspec update`. Keep specs and changes in version control. See [the delivery technology notes](knowledge/technology/delivery-components.md) for the planned provider extension.

Follow [the multi-repository change workflow](knowledge/technology/multi-repo-change-workflow.md) for system changes.

1. Start with a dedicated control branch and worktree from a recorded base revision.
2. Use OpenSpec in that worktree for requirements review, read-only analysis of primary child checkouts, impact analysis, design, acceptance criteria, and tasks.
3. After review identifies the affected children, create a development branch and worktree only for each approved child. Record their base revisions, branches, paths, and responsibilities in the OpenSpec change before implementation.
4. Implement in the relevant change worktrees and record verification and integration evidence in the control worktree. Archive the OpenSpec change when the required work and verification are complete.
5. Confirm authorization and clean state before removing any worktree.
