# Technical design

## Summary

Add separate development, QA, and release risk review contexts to `ai-e2e-skill run` for both delivery modes.

## Current behavior and constraints

The skill composes development and verification without requiring separate context. Development can deploy to dev/test for verification. The workspace retains its existing human approval and deployment authorization requirements.

## Proposed design

Use a fresh subagent with no inherited history per role. The coordinator supplies absolute artifact paths and a scoped task. QA owns test design and execution, starts from the requirements before implementation, and receives the tested target when it is ready. Corrections are routed through failure evidence and a replacement candidate. Record role IDs and the current candidate's evidence for resume.

Once the candidate's required verification is current and passing and the change is otherwise ready for release, give a new reviewer the candidate, test and evaluation evidence, and the release runbook. The orchestrator checks the assessment against the exact revision or build and destination before invoking release or any automatic promotion. Missing, stale, or blocking evidence leaves release pending.

## Affected repositories and contracts

| Repository | Base | Branch | Worktree and role |
| --- | --- | --- | --- |
| Control | `main` at `5a215b90b68550587c82d9c94d6eeb9c550d9061` | `sdd/isolate-delivery-contexts` | `../ai_coding_e2e-worktrees/isolate-delivery-contexts/` for the OpenSpec contract and workspace guidance |
| `ai-e2e-skill` | `main` at `64391a97c32169d07552805cfb0f0e07bc25b379` | `codex/isolate-delivery-contexts` | `repositories/ai-e2e-skill/` under the control change worktree for the canonical workflow and handoff |

## Acceptance and test plan

Use local skill tests and inspect the workflow against the scenarios in the delta spec. Check fresh-context launch, QA planning order, minimized handoffs, approval continuity, independent assessment, release blocking, and authorization. Comparative evaluation requires a captured traffic source and configured replay runner, which this workspace does not provide for this skill. Record that separately from local checks.

## Rollout and rollback

The skill takes effect when the reviewed child package is adopted. Revert the package change and corresponding control guidance to roll it back.
