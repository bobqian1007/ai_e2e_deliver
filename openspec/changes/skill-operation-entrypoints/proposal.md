# Proposal

## Why

A coding agent needs to distinguish a standalone setup request from a request to finish a skill's workflow. Users should be able to initialize or check prerequisites directly and invoke a workflow once.

## What Changes

- Add explicit entry points to the six workspace-owned skills other than Development, which supplies the reference pattern.
- Keep workflow stages under a single run entry point. Give each skill a standalone setup or readiness action only where it has a distinct result.
- Keep OpenSpec responsible for resolving change state and artifact paths, and preserve the existing approval and external messaging rules.

## Capabilities

### New Capabilities

- `skill-operation-entrypoints` gives workspace skills independently invokable operations and a resumable workflow entry point.

### Modified Capabilities

None.

## Impact

Delivery, Workspace Creator, Verification, Testing, Evaluation, Requester Notification, and the control workspace's skill documentation.
