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

### Requirement: Isolate development and QA context

The orchestrator SHALL assign development and QA to distinct subagents that start without inherited conversation history. It SHALL pass only scoped instructions and the artifacts needed for each stage.

#### Scenario: QA plans independently
- **WHEN** requirements are ready
- **THEN** a QA subagent derives test cases before implementation from the requirements and regression sources and uses the technical design to prepare test data and execution
- **AND** QA does not receive development conversations or working notes

#### Scenario: QA verifies a candidate
- **WHEN** an approved candidate is ready for verification
- **THEN** QA receives its exact identity, test target, and required verification artifacts and independently records evidence
- **AND** any development rework receives a scoped failure report

#### Scenario: Isolation cannot be established
- **WHEN** a fresh context or the required scoped handoff is unavailable
- **THEN** the orchestrator reports the affected stage as blocked and preserves completed evidence

### Requirement: Assess release risk independently

The orchestrator SHALL require a fresh independent risk assessment for a verified release candidate before any action that can deploy it to the release target.

#### Scenario: Verification finishes for a release-ready candidate
- **WHEN** the candidate is otherwise ready for release and all required verification has current passing evidence
- **THEN** a new reviewer subagent receives scoped release evidence without inherited conversation history and records findings and a release verdict for the candidate and target
- **AND** a clear verdict is required in addition to deployment authorization

#### Scenario: Risk gate prevents release
- **WHEN** required verification or assessment evidence is missing, failing, blocking, or stale for the current candidate and target
- **THEN** release stays pending and the orchestrator records the blocker

#### Scenario: QA needs an environment
- **WHEN** authorized dev or test deployment is required to run verification
- **THEN** it may proceed before the risk assessment if it cannot promote the candidate to the release target
