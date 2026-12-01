# Technical design

## Summary

Expose standalone skill operations and retain one invocation for each complete workflow. The [proposal](proposal.md), [requirements](specs/skill-operation-entrypoints/spec.md), and [design](design.md) describe the scope and routing contract.

## Current behavior and constraints

The delivery skill resolves local OpenSpec and delegates to child skills. OpenSpec supplies the owning planning root, schema, change artifacts, and dependency state. Delivery records mode, scope, approval, and resume evidence in `delivery.md`. The shared verification skill owns initialization and common readiness checks. Existing commands and authorized external effects retain their current constraints.

## Proposed design

| Skill | Entry points | Workflow behavior |
| --- | --- | --- |
| AI E2E Delivery | `init`, `check`, `run` | Workspace setup provisions authorized prerequisites. Run advances through planning, review, implementation, verification, and handoff using recorded evidence. |
| Workspace Creator | `init`, `check` | Default init gathers source facts, creates the approved workspace structure, initializes OpenSpec, and verifies the result. Check inspects an existing target. |
| Verification | `init`, `check`, `run` | Init creates the five missing verification artifacts. Run prepares or executes the applicable workflows within requested scope and reports results. |
| Testing | `check`, `run` | Run resolves configuration through Verification, then derives cases, prepares data, runs cases when in scope and approved, and records results. |
| Evaluation | `check`, `run` | Run resolves configuration through Verification, plans comparable inputs, runs the benchmark when in scope and approved, and records results. |
| Requester Notification | `check`, `run` | Check resolves route and prerequisites. Run handles the decision request, authorized delivery, and reply or in-chat fallback. |

Use the existing OpenSpec CLI to resolve change state and locate artifacts for change-scoped operations. Delivery initialization targets the workspace. Verification initialization targets an existing change and cannot scaffold one as a side effect. Standalone checks report missing prerequisites. For direct verification execution, resolve the associated delivery review record where applicable and enforce the same execution gate. For a run requested only through planning, stop at the requested planning output.

## Affected repositories and contracts

| Repository | Proposed scope |
| --- | --- |
| Control workspace | Base `baeb3545af22a532783e96696d047710c8fdd021`. Track design and evidence and document the entry-point convention. |
| `ai-e2e-skill` | Canonical operation routing and setup guidance, based on the default branch containing merged PR 1. |
| `aicoding-workspace-skill` | Canonical init/check routing and reuse of the existing generator. |
| `verification-skill` | Shared change resolution, setup, readiness, and execution gate. |
| `testing-skill` | Direct check and staged run routing through Verification prerequisites. |
| `evaluation-skill` | Direct check and staged run routing through Verification prerequisites. |
| `user-notify-skill` | Route check and complete decision-request workflow with existing authorization. |

Record each exact child revision, branch, and worktree path before implementation, after approval.

## Acceptance and test plan

Use [test cases](testing/test-cases.md) and [test data and execution](testing/test-datas.md) to verify artifact preservation, direct and delegated invocation, resume, approval enforcement, and contact fallback. Exercise environment checks and workflow routing in disposable local fixtures with simulated external operations. The [evaluation plan](evaluation/evaluation-plan.md) covers behavioral changes to agent instructions.

## Rollout and rollback

Verify compatible skill routing together from the child change worktrees. Keep the canonical skill metadata and forwarding paths. If needed, roll back the affected skill revisions together and retain existing OpenSpec artifacts and results.
