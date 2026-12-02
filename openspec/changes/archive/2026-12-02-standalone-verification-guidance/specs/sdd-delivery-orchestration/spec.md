## ADDED Requirements

### Requirement: Provide verification guidance to standalone OpenSpec workflows

Workspace initialization SHALL add advisory verification guidance for OpenSpec task planning, apply, and archive to the active local project configuration.

#### Scenario: Standalone workflow reads verification guidance

- **WHEN** initialization completes and the OpenSpec CLI produces task, apply, or archive instructions
- **THEN** the instructions identify the verification artifacts and actions relevant to that workflow

#### Scenario: Workspace already has local guidance

- **WHEN** initialization is run on an existing workspace and repeated
- **THEN** its schema, settings, and local guidance are preserved and each bundled entry is added at most once
