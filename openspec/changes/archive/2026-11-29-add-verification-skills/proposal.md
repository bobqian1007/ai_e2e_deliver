# Proposal

## Why

Deterministic tests establish whether implementation behavior matches requirements. Agent and algorithm changes also need comparative evaluation to detect quality or performance regressions on realistic inputs.

## What Changes

- Add a verification skill that initializes change artifacts, checks environment readiness, and routes work to testing, evaluation, or both.
- Add staged deterministic testing artifacts and a reproducible evaluation benchmark and report.
- Document how to find and reuse test cases, datasets, and environment runbooks.

## Capabilities

### New Capabilities

- `change-verification` covers deterministic testing and comparative evaluation for OpenSpec changes.

### Modified Capabilities

None.

## Impact

The control repository gains three discoverable skills, OpenSpec requirements, and verification technology guidance. Service repositories and verification backends continue to supply their own tools, environments, and access documentation.
