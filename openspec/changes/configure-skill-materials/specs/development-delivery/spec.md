## ADDED Requirements

### Requirement: Resolve workspace development materials

The development skill and OpenSpec technical design guidance SHALL use development materials from the control worktree that owns the change.

#### Scenario: Workspace development material is configured

- **WHEN** the worktree has `knowledge/technology/develop/tech-design.md` and project rules under `knowledge/technology/develop/coding-rules/`
- **THEN** the skill uses that template and applicable nested project rules while writing the technical design to the OpenSpec artifact path

#### Scenario: A workspace still uses the legacy layout

- **WHEN** the new template is absent or the new coding rules folder has no project rule files
- **THEN** the skill consults the legacy location for each missing material and uses the OpenSpec template when neither workspace override exists
