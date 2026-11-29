# Product knowledge

The workspace supports AI-assisted software delivery across child repositories. Engineers coordinate requirements, review, implementation, and verification through OpenSpec changes in the control repository.

| Capability | Behavior | Sources |
| --- | --- | --- |
| Workspace setup and SDD | Bootstrap indexed knowledge, a child repository inventory, and workspace skill discovery. Use OpenSpec for proposals, specifications, design, tasks, and change history. | [Delivery components](../technology/delivery-components.md) |
| Delivery orchestration | Coordinate setup, design, development, verification, and requester handoff. A bounded simple request can proceed after an agent review when authorized. Normal requests require explicit requester approval of the design and verification package before implementation or test execution. | [Orchestration requirements](../../openspec/specs/sdd-delivery-orchestration/spec.md) · [Archived technical design](../../openspec/changes/archive/2026-11-29-add-ai-e2e-skill/tech-design.md) · [Orchestration workflow](../technology/delivery-components.md#delivery-orchestration) |
| Development delivery | Review `tech-design.md` and the affected repository set before implementation. Use test-first changes in the approved child worktrees and capture release and smoke-check evidence for an authorized dev or test target. | [Development requirements](../../openspec/specs/development-delivery/spec.md) · [Archived development change](../../openspec/changes/archive/2026-11-29-add-develop-skill/design.md) |
| Change verification | Route deterministic behavior to testing and agent or algorithm changes to comparative evaluation. Draft regression cases from requirements, prepare execution after technical design, and record the verdict and evidence. Mixed changes use both workflows. | [Verification requirements](../../openspec/specs/change-verification/spec.md) · [Archived verification change](../../openspec/changes/archive/2026-11-29-add-verification-skills/design.md) · [Verification guide](../technology/verification.md) |
| Requester notification | Ask the requester for a blocking decision through an authorized, configured external route. Use the active task when external delivery is unavailable or unauthorized. | [Notification skill entry point](../../.agents/skills/user-notify-skill/SKILL.md) · [Delivery components](../technology/delivery-components.md) |

An operations skill is planned. Its scope and component-specific test and deployment targets are 待补充.
