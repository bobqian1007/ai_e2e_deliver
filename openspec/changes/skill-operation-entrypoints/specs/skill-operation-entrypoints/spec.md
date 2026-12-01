## Purpose

Give requesters predictable ways to initialize, check, and invoke workspace skill workflows.

## ADDED Requirements

### Requirement: Route standalone skill operations

Each covered skill SHALL define its default workflow and document standalone setup or readiness operations where applicable. An explicit standalone invocation SHALL finish after the requested operation and summarize its result.

#### Scenario: Initialize verification for an existing change
- **WHEN** the requester asks to initialize Verification for an OpenSpec change
- **THEN** the skill creates only missing verification artifacts at the resolved change path, preserves existing content, and reports what was created or reused

#### Scenario: Check readiness without executing a workflow
- **WHEN** the requester asks a skill to check readiness
- **THEN** the skill reports prerequisites and blockers without initializing the workspace, executing tests or evaluations, deploying, or sending messages

### Requirement: Coordinate a workflow from one invocation

A default workflow invocation SHALL advance through its applicable stages within the requested scope. Change-scoped workflows SHALL use the owning OpenSpec worktree and current artifacts to determine where to resume.

#### Scenario: Resume an approved delivery change
- **WHEN** a delivery workflow is invoked for a change with a current approval and completed planning
- **THEN** the workflow resumes the next applicable stage and reuses current evidence

#### Scenario: Verification is called directly before approval
- **WHEN** the requester runs Verification, Testing, or Evaluation directly for a normal delivery change whose recorded approval is pending or stale
- **THEN** the skill stops before execution and reports the approval required

#### Scenario: A contact route is available without sending authorization
- **WHEN** a requester notification workflow finds a configured route and external messaging authorization is missing
- **THEN** it uses the active task for the decision and preserves the workflow's pending state
