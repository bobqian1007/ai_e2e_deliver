# Technical Design

The owning control worktree supplies the source indexes. Canonical skill instructions live in the primary child's checkout after integration. Resolve installed skill references from the canonical skill directory and organization runbooks from the owning control worktree.

The same lookup order applies per material: component, workspace default, legacy verification notes, then existing repository evidence. Configured but inaccessible required material is reported by source and owner. Check mode only reports readiness. Change-specific inputs and outcomes stay in their existing OpenSpec artifacts.

## Repository scope

Control base: `main` at `c761156`. Control branch: `sdd/configure-skill-materials`.

Child worktrees are under this control worktree's `repositories/` directory and use `codex/configure-skill-materials`.

| Repository | Base on main | Responsibility |
| --- | --- | --- |
| ai-e2e-skill | `277b9bafee6e2403f75f050bd3931ce9963b5ab8` | Seed starter indexes during workspace setup |
| verification-skill | `35c31e1f92bd92ca0842082be2772b1daf4c4ea6` | Share source and readiness resolution |
| testing-skill | `4b79e3682a8245b1a2625c17e0386dac42936092` | Resolve cases, fixtures, environments, and tools |
| evaluation-skill | `008a716a937d73f988c3d174e49791856b61d857` | Resolve datasets, comparators, metrics, and runners |

## Verification and rollout

Check strict OpenSpec validation, skill frontmatter and local references, fresh initialization, existing custom-file preservation, and lookup walkthroughs for component overrides, fallback, and inaccessible sources. Roll out the contract and canonical instructions together. Earlier workspaces use their existing verification notes until an index is configured. Revert the instruction changes to restore the original lookup path.

## Development materials follow-up

Use `knowledge/technology/develop/tech-design.md` as the workspace template override and discover project Markdown recursively under `knowledge/technology/develop/coding-rules/`. If no new template exists, use the legacy override before the OpenSpec default. If the new rules folder contains no project rule files, use the legacy rules directory. Keep the produced OpenSpec document at the resolved artifact path. Align the control and bundled schemas, Develop preflight and instructions, and the delivery bootstrap.

The follow-up uses control branch `sdd/configure-develop-materials` from `main` at `4205ee6`. The child worktrees below are relative to this control worktree and both use `codex/configure-develop-materials`.

| Child worktree | Main base | Responsibility |
| --- | --- | --- |
| `repositories/develop-skill/` | `3743b2765671620f3068f48984d7b4f286ff7fd4` | Development material lookup and preflight |
| `repositories/ai-e2e-skill/` | `b4b585804bb55c7c717e41e46528cdb9c0cc0586` | Development guide bootstrap and bundled schema |
