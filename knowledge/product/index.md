# Product knowledge

Document each app, platform, or exposed interface with its consumers, capabilities, and known release phase or version. A platform can serve other systems through APIs, events, or files. Link the maintained contract when there is one.

## Product goals and feedback

Record the outcome each offering aims to achieve for its consumers. Cite user comments, reviews, ratings, or research where they inform a goal or show progress. Product goals and feedback sources for this workspace are 待补充.

## Surfaces and consumers

| Surface | Consumers | Capabilities and evidence |
| --- | --- | --- |
| Control workspace | Engineers coordinating changes across repositories | Workspace setup, indexed knowledge, skill discovery, and OpenSpec proposals, specifications, design, tasks, and change history. [Delivery components](../technology/delivery-components.md) |
| Delivery orchestration skill | Engineers coordinating delivery | Coordinate setup, design, development, verification, and requester handoff according to the [delivery approval rules](../business/index.md#actors-and-delivery-rules). [Orchestration requirements](../../openspec/specs/sdd-delivery-orchestration/spec.md) · [Archived technical design](../../openspec/changes/archive/2026-11-29-add-ai-e2e-skill/tech-design.md) · [Orchestration workflow](../technology/delivery-components.md#delivery-orchestration) |
| Development skill | Engineers implementing approved changes | Review technical design and affected repositories, implement test-first changes in child worktrees, and capture release and smoke-check evidence from authorized dev or test delivery. [Development requirements](../../openspec/specs/development-delivery/spec.md) · [Archived development change](../../openspec/changes/archive/2026-11-29-add-develop-skill/design.md) |
| Verification skills | Engineers verifying changes | Draft regression cases, prepare execution after technical design, and capture verdicts and evidence from deterministic testing, comparative evaluation, or both. [Verification requirements](../../openspec/specs/change-verification/spec.md) · [Archived verification change](../../openspec/changes/archive/2026-11-29-add-verification-skills/design.md) · [Verification guide](../technology/verification.md) |
| Knowledge skill | Engineers maintaining workspace documentation | Check documentation for scope, evidence, and gaps, and apply source-backed improvements on request. [Knowledge skill](../../.agents/skills/knowledge-skill/SKILL.md) |
| Requester notification skill | Requesters who need to make a delivery decision | Ask for a blocking decision through an authorized, configured external route, with the active task as a fallback. [Notification skill](../../.agents/skills/user-notify-skill/SKILL.md) · [Delivery components](../technology/delivery-components.md) |

## Availability

The table summarizes documented capabilities. Release versions, component-specific test and deployment targets, and interfaces consumed by other systems are 待补充. The operations skill is planned and its scope is 待补充.

See [Business](../business/index.md) for delivery approval rules and [Technology](../technology/index.md) for implementation and engineering guidance.
