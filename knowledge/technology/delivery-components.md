# Delivery components

| Component | Current decision |
| --- | --- |
| AI coding workspace | The control workspace holds shared knowledge, OpenSpec artifacts, repository inventory, and cross-repository coordination. The workspace creator skill provides the scaffold and defines the workspace and SDD provider contracts. |
| SDD framework | OpenSpec is the first provider. See the [repository inventory](../../repositories/index.md) for its source checkout. |
| [User notification skill](../../.agents/skills/user-notify-skill/SKILL.md) | Routes blocking questions through the [email](user-notify/email.md) or [Slack](user-notify/slack.md) guide when the requester has authorized the recipient, method, and purpose. Account and requester routing are 待补充. |
| [Development skill](development.md) | Checks workspace readiness and takes a requirement or change through technical design review, child worktrees, TDD, and verified dev or test delivery. |
| [Verification skill](../../.agents/skills/verification-skill/SKILL.md) | Initializes per-change artifacts, checks readiness, and coordinates [deterministic testing and comparative evaluation](verification.md). |
| [Delivery orchestration](#delivery-orchestration) | Initializes delivery prerequisites and coordinates OpenSpec, development, verification, and requester handoff. |
| [Knowledge skill](../../.agents/skills/knowledge-skill/SKILL.md) | Checks and improves the workspace knowledge base across business, product, and technology. |
| Operations skill | Planned for a later milestone. Scope is 待补充. |

## Skill ownership and discovery

The control repository tracks Codex entry points for orchestration, development, notification, verification, testing, evaluation, and knowledge maintenance in `.agents/skills/`. Each entry point locates the primary control checkout through Git's common directory and reads the canonical skill from its child checkout. The owning control worktree supplies the OpenSpec change and knowledge files. Use the [repository inventory](../../repositories/index.md) to locate missing child checkouts.

The workspace creator's source is `repositories/aicoding-workspace-skill/SKILL.md`. The generator is `scripts/create_workspace.py` in that checkout, and `references/workspace-contract.md` and `references/sdd-contract.md` describe the workspace layout and provider lifecycle.

## Skill operations

The workspace-owned delivery, workspace creation, verification, testing, evaluation, and requester notification skills expose agent entry points in their canonical `SKILL.md` files. An explicit `init` sets up owned prerequisites or artifacts and reports the result. An explicit `check` inspects readiness and reports blockers. Each skill declares the operations it supports and its default.

Invoke `run` once to continue through the applicable workflow stages. For change-scoped operations, resolve the owning control worktree and current artifacts through OpenSpec. Preserve existing state on resume. The normal-mode approval gate applies to direct or delegated execution. Verification owns change-scoped test and evaluation initialization. Workspace Creator uses `init` as its default workflow.

## Delivery orchestration

For multiple independently acceptable outcomes or staged releases, use the [program workflow](../../repositories/ai-e2e-skill/references/program.md). Resume from `openspec/programs/<id>/slices.md` in the owning control worktree. Program approval covers the plan. Each slice retains its own change gate. Record shared contracts and cumulative acceptance in `program.md` and approvals in `decisions.md`.

Start with the [AI E2E delivery skill entry point](../../.agents/skills/ai-e2e-skill/SKILL.md). The child package owns `scripts/workspace.py` for workspace discovery and directory initialization, plus setup and handoff instructions in `references/`. Setup resolves the required skills and the local OpenSpec planning root and provisions missing workflow assets while preserving existing files. The orchestrator uses the OpenSpec CLI for artifact dependencies and paths, then delegates implementation and execution to the development and verification skills. [Archived design](../../openspec/changes/archive/2026-11-29-add-ai-e2e-skill/design.md)

The owning change's `delivery.md` records the selected mode and scope. For a normal request, it also records the exact reviewed technical design, test cases, test data, any applicable evaluation plan, and the requester's decision. Normal-mode approval precedes child development worktree creation, implementation, delivery, and test or evaluation execution. Material changes to the approved package require renewed approval. [Orchestration requirements](../../openspec/specs/sdd-delivery-orchestration/spec.md)

At handoff, report the tested revision or build, actual verdict, technical design, test report, applicable evaluation report, and actual pull request links or publication blockers. The archived acceptance report covers local bootstrap checks and simple and normal walkthroughs using simulated responses. [Archived test report](../../openspec/changes/archive/2026-11-29-add-ai-e2e-skill/testing/test-report.md)

## SDD provider

The workspace uses `openspec --version` to detect OpenSpec, `openspec init . --tools codex` to initialize it, Codex skill discovery for generated workflows, and `openspec update` to refresh those workflows. Verification checks the CLI, configuration, durable artifacts, and generated skills. Global installation requires approval.

[Workspace configuration](../../openspec/config.yaml) selects the project-local [`develop-driven` schema](../../openspec/schemas/develop-driven/schema.yaml). The [archived development design](../../openspec/changes/archive/2026-11-29-add-develop-skill/design.md) records validation with OpenSpec 1.17.0. On 2026-11-29, the installed CLI reported 1.17.0 and the separate OpenSpec source checkout declared 2.2.0 in `repositories/OpenSpec/package.json`. Check the CLI on `PATH` when verifying schema behavior.

When another provider is introduced, define how it is detected, installed, initialized, discovered, updated, and verified. These are workspace lifecycle expectations. The delivery automator invokes OpenSpec through its CLI. A common interface for additional providers is 待补充.
