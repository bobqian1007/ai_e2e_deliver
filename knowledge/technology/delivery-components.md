# Delivery components

| Component | Current decision |
| --- | --- |
| AI coding workspace | The control workspace holds shared knowledge, OpenSpec artifacts, repository inventory, and cross-repository coordination. The workspace creator skill provides the scaffold and defines the workspace and SDD provider contracts. |
| SDD framework | OpenSpec is the first provider. See the [repository inventory](../../repositories/index.md) for its source checkout. |
| [User notification skill](../../.agents/skills/user-notify-skill/SKILL.md) | Routes blocking questions through the [email](user-notify/email.md) or [Slack](user-notify/slack.md) guide when the requester has authorized the recipient, method, and purpose. Account and requester routing are 待补充. |
| [Development skill](development.md) | Checks workspace readiness and takes a requirement or change through technical design review, child worktrees, TDD, and verified dev or test delivery. |
| [Verification skill](../../.agents/skills/verification-skill/SKILL.md) | Initializes per-change artifacts, checks readiness, and coordinates [deterministic testing and comparative evaluation](verification.md). |
| SDD execution automator | Planned. Responsibility and integration points are 待补充. |
| Operations skill | Planned for a later milestone. Scope is 待补充. |

## Skill ownership and discovery

The control repository tracks Codex entry points for development, notification, verification, testing, and evaluation in `.agents/skills/`. Each entry point locates the primary control checkout through Git's common directory and reads the canonical skill from its child checkout. The owning control worktree supplies the OpenSpec change and knowledge files. Use the [repository inventory](../../repositories/index.md) to locate missing child checkouts.

The workspace creator's source is `repositories/aicoding-workspace-skill/SKILL.md`. The generator is `scripts/create_workspace.py` in that checkout, and `references/workspace-contract.md` and `references/sdd-contract.md` describe the workspace layout and provider lifecycle.

## SDD provider

The workspace uses `openspec --version` to detect OpenSpec, `openspec init . --tools codex` to initialize it, Codex skill discovery for generated workflows, and `openspec update` to refresh those workflows. Verification checks the CLI, configuration, durable artifacts, and generated skills. Global installation requires approval.

[Workspace configuration](../../openspec/config.yaml) selects the project-local [`develop-driven` schema](../../openspec/schemas/develop-driven/schema.yaml). The [archived development design](../../openspec/changes/archive/2026-11-29-add-develop-skill/design.md) records validation with OpenSpec 1.17.0. On 2026-11-29, the installed CLI reported 1.17.0 and the separate OpenSpec source checkout declared 2.2.0 in `repositories/OpenSpec/package.json`. Check the CLI on `PATH` when verifying schema behavior.

When another provider is introduced, define how it is detected, installed, initialized, discovered, updated, and verified. These are workspace lifecycle expectations. The plugin interface and how the automator invokes a provider are 待补充.
