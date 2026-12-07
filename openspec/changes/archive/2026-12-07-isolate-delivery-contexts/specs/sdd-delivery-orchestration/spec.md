## ADDED Requirements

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
