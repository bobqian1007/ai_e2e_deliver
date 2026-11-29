# Delivery components

| Component | Current decision |
| --- | --- |
| AI coding workspace | The control workspace holds shared knowledge, OpenSpec artifacts, repository inventory, and cross-repository coordination. The workspace creator skill provides the initial setup. |
| SDD framework | OpenSpec is the first provider. See the [repository inventory](../../repositories/index.md) for its source checkout. |
| User notification skill (`user-notify-skill`) | Routes requests for human decisions through an authorized [contact method](user-notify/) when delivery is blocked. |
| Development skill (`develop-skill`) | Takes a requirement or OpenSpec change through technical design review, child worktrees, TDD, and verified dev/test delivery. The `develop-driven` schema tracks `tech-design.md` for review. |
| [Verification skill](../../.agents/skills/verification-skill/SKILL.md) | Initializes per-change artifacts, checks readiness, and coordinates [deterministic testing and comparative evaluation](verification.md). |
| [Delivery automator](../../.agents/skills/ai-e2e-skill/SKILL.md) | Initializes delivery prerequisites and coordinates OpenSpec, development, verification, and requester contact. Normal delivery requires requester approval of technical design, test cases, and test data before implementation and test execution. |
| Operations skill | Planned for a later milestone. Scope is 待补充. |

## SDD provider

The workspace uses `openspec --version` to detect OpenSpec, `openspec init . --tools codex` to initialize it, Codex skill discovery for generated workflows, and `openspec update` to refresh those workflows. Verification checks the CLI, configuration, durable artifacts, and generated skills. Global installation requires approval.

When another provider is introduced, define how it is detected, installed, initialized, discovered, updated, and verified. These are workspace lifecycle expectations. The delivery automator invokes OpenSpec through its CLI. A common interface for additional providers is 待补充.
