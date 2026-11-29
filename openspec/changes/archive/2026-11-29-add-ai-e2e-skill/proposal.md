# Proposal

## Why

Run OpenSpec delivery from requirements through verification with a single skill invocation. Request human input when required by the chosen workflow or when a material issue prevents progress.

## What Changes

- Add the standalone `ai-e2e-skill` repository and register its entry point in the control workspace.
- Compose OpenSpec, development, verification, and requester notification. Include first-run setup and simple and normal delivery workflows.

## Capabilities

### New Capabilities

- `sdd-delivery-orchestration` covers bootstrap, review, blocker handling, and delivery handoff.

### Modified Capabilities

## Impact

The control workspace gains a discovery entry point and updated integration notes. The new child repository owns the orchestrator and its setup helper. Existing delivery skill interfaces remain the integration points.
