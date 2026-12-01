## ADDED Requirements

### Requirement: Resolve organization-specific verification material

Verification, Testing, and Evaluation SHALL resolve relevant material from the owning control worktree's technology indexes before consulting legacy verification notes. The same lookup shall apply to direct and delegated calls.

#### Scenario: A component has a configured source

- **WHEN** the applicable workflow index lists a source for the affected component
- **THEN** the workflow uses its runbook and records the selected source in the corresponding change artifact

#### Scenario: The workspace uses legacy verification notes

- **WHEN** the workflow index or an applicable entry is absent
- **THEN** the workflow looks for an applicable source in the existing verification notes and affected repository

#### Scenario: A configured runbook is unavailable

- **WHEN** a required configured source cannot be read or accessed
- **THEN** the workflow identifies the source and affected work as blocked and continues independent preparation

#### Scenario: The workspace already has an organization index

- **WHEN** delivery initialization encounters an existing testing or evaluation index
- **THEN** it preserves its contents and seeds only missing starter indexes
