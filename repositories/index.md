# Repository inventory

Paths are relative to the primary control checkout. The control repository owns this inventory. Change-specific mappings belong in each OpenSpec change design.

| Repository | Responsibility | Primary checkout | Source | Default branch | Integration | Status |
| --- | --- | --- | --- | --- | --- | --- |
| OpenSpec | Initial SDD framework | `repositories/OpenSpec/` | `git@github.com:bobqian1007/OpenSpec.git` | `main` | clone | Available |
| aicoding-workspace-skill | AI coding workspace creator skill | `repositories/aicoding-workspace-skill/` | `git@github.com:bobqian1007/aicoding-workspace-skill.git` | `main` | clone | Available |
| develop-skill | OpenSpec design review, test-first development, and dev/test delivery skill | `repositories/develop-skill/` | `git@github.com:bobqian1007/develop-skill.git` | `main` | clone | Available |
| user-notify-skill | Notify the requester when delivery needs a human decision | `repositories/user-notify-skill/` | `git@github.com:bobqian1007/user-notify-skill.git` | `main` | clone | Available |
| verification-skill | Verification routing, artifact initialization, and environment checks | `repositories/verification-skill/` | `git@github.com:bobqian1007/verification-skill.git` | `main` | clone | Available |
| testing-skill | Deterministic and regression testing | `repositories/testing-skill/` | `git@github.com:bobqian1007/testing-skill.git` | `main` | clone | Available |
| evaluation-skill | Agent and algorithm regression evaluation | `repositories/evaluation-skill/` | `git@github.com:bobqian1007/evaluation-skill.git` | `main` | clone | Available |
| ai-e2e-skill | OpenSpec delivery orchestration, review gates, and requester handoff | `repositories/ai-e2e-skill/` | `git@github.com:bobqian1007/ai-e2e-skill.git` | `main` | clone | Available on `main` after [initial skill PR merge](https://github.com/bobqian1007/ai-e2e-skill/pull/1) |
| knowledge-skill | Audit and improve business, product, and technology knowledge | `repositories/knowledge-skill/` | `git@github.com:bobqian1007/knowledge-skill.git` | `main` | clone | Available |

Keep primary checkouts on their default branches for analysis and as worktree origins. See the [multi-repository change workflow](../knowledge/technology/multi-repo-change-workflow.md) for the review and mapping required before creating development worktrees.

Each available skill repository owns its canonical `SKILL.md`. The control repository holds the Codex entry points for orchestration, development, notification, verification, testing, evaluation, and knowledge maintenance. [Skill ownership and discovery](../knowledge/technology/delivery-components.md#skill-ownership-and-discovery)
