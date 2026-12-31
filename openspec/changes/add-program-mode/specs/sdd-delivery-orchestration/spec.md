## ADDED Requirements

### Requirement: Route and plan programs
The orchestrator SHALL choose program planning for independently acceptable outcomes, staged releases, coexistence migrations or an unreviewable package. It SHALL preserve existing gates for individual changes.
#### Scenario: Small unclear request
- **WHEN** a single small outcome lacks rules
- **THEN** clarify and use normal review
#### Scenario: Scope grows
- **WHEN** normal planning reveals multiple releases
- **THEN** preserve prior work, stop before implementation and map every source requirement to an outcome or explicit disposition
#### Scenario: Invalid plan
- **WHEN** coverage, dependency or acceptance checks fail
- **THEN** report offending IDs and block plan approval

### Requirement: Govern independent slices
The orchestrator SHALL obtain requester approval of the program before delivery and apply the existing change gate separately to each ready slice.
#### Scenario: Approved plan
- **WHEN** only the program is approved
- **THEN** prepare the next ready change with a program backlink and require its own gate before execution
#### Scenario: Changed contract
- **WHEN** a shared contract changes
- **THEN** pause affected consumers and their affected dependents for renewed program and slice review while preserving unrelated approvals
#### Scenario: Local revision
- **WHEN** only a slice design changes
- **THEN** reopen only its own review

### Requirement: Resume and accept programs
The orchestrator SHALL persist progress, decisions and regression evidence across sessions.
#### Scenario: Resume
- **WHEN** a session resumes from program files
- **THEN** identify the next eligible action without recreating an existing change
#### Scenario: Acceptance
- **WHEN** slices finish
- **THEN** require passing cumulative regression, checked success measures and delivered, deferred or rejected status for every requirement before completion
