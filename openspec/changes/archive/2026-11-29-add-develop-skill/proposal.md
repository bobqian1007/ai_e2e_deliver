## Why

The workspace needs a repeatable handoff from an OpenSpec requirement to a technical review, test-first implementation, and a verified non-production release.

## What Changes

- Create `develop-skill` as a standalone child Git repository with a workspace skill entry point.
- Extend the workspace OpenSpec workflow with a required `tech-design.md` for engineering review.
- Document where teams keep an optional design template and coding rules.
- Define worktree, TDD, and dev/test deployment steps in the development skill.

## Capabilities

### New Capabilities

- `development-delivery` covers technical review and implementation through non-production verification.

### Modified Capabilities

## Impact

The control repository owns the OpenSpec schema, knowledge, and skill registration. The new child repository owns the development workflow instructions. Service deploy procedures remain in each service repository.
