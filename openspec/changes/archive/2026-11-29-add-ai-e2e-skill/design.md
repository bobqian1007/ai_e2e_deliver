# Design

## Context

The development skill owns technical review and test-first implementation. Verification owns test planning, execution readiness, deterministic testing, and evaluation. OpenSpec owns change status and artifact paths.

## Goals

Provide an end-to-end orchestration entry point, including a resumable approval checkpoint and first-run setup.

## Decisions

- Resolve the control worktree and primary checkout explicitly. Persist review and delivery evidence in the owning OpenSpec change so approvals can be verified on resume.
- Use the OpenSpec CLI to advance artifacts in dependency order. Compose the development and verification skills at their phase boundaries.
- A small Python helper validates the workspace and creates common missing local directories. Provider commands and the owning skills initialize their artifacts; dependency installation and external actions follow workspace sources and permissions.

## Risks and trade-offs

- Normal-mode approval can become stale. Tie it to the reviewed artifacts and reopen it after material changes.
- Contact and publication vary by workspace. Record actual delivery, PR, and test results and ask through the notification skill when a prerequisite is missing.
