# change-verification Specification

## Purpose
Give OpenSpec changes a repeatable workflow for testing deterministic behavior and detecting agent or algorithm regressions.

## Requirements

### Requirement: Route verification by change impact

The verification skill SHALL initialize missing testing and evaluation artifacts for the selected change, preserve existing artifacts during initialization, and select the required workflows from the impact on deterministic and agent or algorithm behavior.

#### Scenario: Deterministic change

- **WHEN** a change affects deterministic behavior only
- **THEN** the skill selects testing and records evaluation as not applicable

#### Scenario: Mixed change

- **WHEN** a change affects both deterministic behavior and an agent or algorithm
- **THEN** the skill selects both workflows and checks each workflow's prerequisites before execution

#### Scenario: Repeated initialization

- **WHEN** a change already contains some verification artifacts
- **THEN** the skill creates the missing artifacts and preserves existing content

### Requirement: Produce staged deterministic testing evidence

The testing skill SHALL derive new and affected regression cases from the requirements, prepare execution data after technical design is available, and record actual execution steps, case outcomes, and a test verdict.

#### Scenario: Requirements are ready before design

- **WHEN** product requirements are available and the technical design is pending
- **THEN** the skill drafts test cases while leaving execution data and results pending

#### Scenario: Test run completes

- **WHEN** the selected test cases run against the intended change
- **THEN** the report records the commands or API steps, expected and actual results, evidence, and the overall outcome

### Requirement: Compare replay results for agent or algorithm changes

The evaluation skill SHALL compare baseline and candidate results on the same versioned production-traffic replay dataset in a test environment. It SHALL support supplemental local datasets and record metrics, acceptance thresholds, and the outcome.

#### Scenario: Comparable runs detect a regression

- **WHEN** paired replay results exceed a predefined acceptable regression limit
- **THEN** the report records the failing metric, its delta, and the affected cases or slices

#### Scenario: Required replay evidence is unavailable

- **WHEN** the replay source, test environment, or comparable baseline is unavailable
- **THEN** the report identifies the blocker and any available partial evidence

### Requirement: Preserve reusable verification metadata

Technology knowledge SHALL document where reusable test cases and evaluation assets are stored and how to retrieve them, including local paths or links to access instructions for hosted sources.

#### Scenario: Find past verification assets

- **WHEN** a later change requires regression coverage
- **THEN** the workflow can locate earlier cases and datasets through the documented paths or runbooks and cite their IDs and versions
