# Proposal

## Why

Independent QA needs to derive coverage without access to the developer's working context. Passing verification should also trigger a fresh assessment of release risks before the candidate can be deployed.

## What Changes

- Delegate development and QA to separate subagents and route their handoffs through scoped artifacts.
- Require a fresh release risk assessment after verification passes and before the release candidate is deployed.

## Capabilities

### Modified Capabilities

- `sdd-delivery-orchestration` gains isolated stage execution and a release risk gate.

## Impact

The control repository records the orchestration contract. The canonical `ai-e2e-skill` owns delegation and the release gate. The delegated skills retain their existing entry points.
