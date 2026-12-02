# Proposal

## Why

Standalone OpenSpec workflows currently provide no workspace-specific verification guidance.

## What Changes

- Merge bundled guidance into the local OpenSpec configuration during AI E2E setup.
- Surface verification artifact paths during tasks, apply, and archive.

## Capabilities

### Modified Capabilities

- `sdd-delivery-orchestration` gains workspace setup for standalone verification guidance.

## Impact

Only the ai-e2e-skill package implements the change. The control repository records requirements and evidence.
