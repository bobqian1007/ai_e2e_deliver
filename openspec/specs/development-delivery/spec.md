# development-delivery Specification

## Purpose
Give engineers a consistent way to review a technical design and deliver the approved work through tested child-repository changes.

## Requirements

### Requirement: Reviewer technical design
The workspace SHALL track a separate `tech-design.md` for changes using its development schema and require it before implementation.

#### Scenario: A custom design template is present
- **WHEN** the change reaches the technical design artifact and the control worktree contains the documented custom template
- **THEN** the agent uses its structure and writes the document at the OpenSpec artifact path

#### Scenario: The custom design template is absent
- **WHEN** the change reaches the technical design artifact without a custom template
- **THEN** the agent uses the default OpenSpec template

### Requirement: Test-first implementation in affected repositories
The development skill SHALL load applicable workspace and repository coding rules, create or reuse worktrees for the reviewed affected repositories, and use unit tests to drive testable behavior changes.

#### Scenario: Reviewed work changes service behavior
- **WHEN** an approved child repository needs a behavior change
- **THEN** the agent records the worktree and base revision and captures the failing unit test before implementing and running it again

### Requirement: Verified non-production deployment
The development skill SHALL use the service's established dev or test release path and record deployment and smoke-check evidence when an authorized target is configured.

#### Scenario: No deployment target is configured
- **WHEN** the implementation is verified and the service has no established dev or test deployment target
- **THEN** the agent records deployment as blocked and preserves the implementation verification evidence
