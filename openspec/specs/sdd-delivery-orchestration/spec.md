# sdd-delivery-orchestration Specification

## Purpose
Coordinate requirements, design, implementation, verification, and requester updates across an AI coding workspace.

## Requirements

### Requirement: Initialize the delivery workspace

The orchestrator SHALL confirm the AI coding control workspace, resolve required skills and OpenSpec, and initialize missing workflow files and folders while preserving existing content.

#### Scenario: First run in a partial workspace
- **WHEN** the control workspace is valid and required setup is missing
- **THEN** the agent installs dependencies from trusted workspace sources when authorized and creates the missing workflow structure

#### Scenario: Workspace cannot be resolved
- **WHEN** the current checkout cannot be identified as an AI coding control workspace
- **THEN** the agent uses requester notification to obtain the workspace location or setup decision before starting delivery

### Requirement: Run the selected approval workflow

The orchestrator SHALL run a design review in both modes and require explicit requester approval of the normal-mode review package before implementation or test execution.

#### Scenario: Simple workflow
- **WHEN** simple mode is in scope and the design review is complete
- **THEN** the agent proceeds through implementation and verification without an extra requester checkpoint unless a separate authorization or blocker applies

#### Scenario: Normal workflow
- **WHEN** technical design, test cases, and test data are ready
- **THEN** the agent sends the requester those artifacts and waits for explicit approval of that package before implementation or test execution

#### Scenario: Reviewed scope changes
- **WHEN** a material change affects an approved normal-mode package
- **THEN** the agent requests approval of the revised package before resuming affected implementation or test execution

### Requirement: Notify the requester with delivery evidence

The orchestrator SHALL use the notification skill for unresolved material decisions and report the technical design, verification report, and pull request links after verification, with an explicit blocker for any unavailable item.

#### Scenario: Material uncertainty blocks work
- **WHEN** the agent cannot resolve a prerequisite or decision from workspace evidence
- **THEN** it asks the requester through the configured authorized route or the active task and continues independent work where possible

#### Scenario: Verification completes
- **WHEN** the required verification workflows finish
- **THEN** the requester receives the actual verdict, the technical design, the test report, and the applicable pull request URLs

### Requirement: Provide verification guidance to standalone OpenSpec workflows

Workspace initialization SHALL add advisory verification guidance for OpenSpec task planning, apply, and archive to the active local project configuration.

#### Scenario: Standalone workflow reads verification guidance

- **WHEN** initialization completes and the OpenSpec CLI produces task, apply, or archive instructions
- **THEN** the instructions identify the verification artifacts and actions relevant to that workflow

#### Scenario: Workspace already has local guidance

- **WHEN** initialization is run on an existing workspace and repeated
- **THEN** its schema, settings, and local guidance are preserved and each bundled entry is added at most once
