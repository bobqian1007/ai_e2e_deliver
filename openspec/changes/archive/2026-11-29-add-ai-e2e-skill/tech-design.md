# Technical design

## Summary

Add the `ai-e2e-skill` agent skill for simple and normal OpenSpec delivery. Both flows produce technical design, test planning, implementation evidence, and a final handoff. The normal flow adds requester approval before implementation or execution.

## Current behavior and constraints

The control workflow owns OpenSpec artifacts and uses primary checkouts for analysis. Development and verification own their existing procedures. The requester must authorize external messaging.

## Proposed design

Bootstrap verifies workspace identity, resolves existing skills or installs missing ones from workspace inventory, and initializes OpenSpec and skill-owned paths. The orchestrator plans and validates one change, records mode and scope, and prepares the technical design and verification package. Simple mode records a design review and advances if allowed by workspace rules. Normal mode records the package and requester response before instructing development or verification to execute. The final handoff uses current evidence and links from the recorded change.

## Affected repositories and contracts

| Repository | Role | Base | Branch | Checkout |
| --- | --- | --- | --- | --- |
| Control | OpenSpec record, discovery, integration notes | `origin/main` at `6c6a0459d06eed3da1be962c14d0ac1e2dcf7e1b` | `sdd/add-ai-e2e-skill` | `../ai_coding_e2e-worktrees/add-ai-e2e-skill/` |
| `ai-e2e-skill` | New standalone local skill repository | New repository | `main` | `repositories/ai-e2e-skill/` relative to the primary control checkout |

## Acceptance and test plan

Check that bootstrap refuses an ordinary repository, finds the primary checkout from a linked worktree, creates missing directories, and preserves data on repeat execution. Validate OpenSpec and the skill package. Exercise the workflow against isolated examples for simple delivery and normal review. External notification and PR publication use the target workspace's available tools and authorizations.

## Rollout and rollback

Adopt the skill via the registered workspace entry point or install the standalone repository as an agent skill. Removing the entry point disables workspace discovery while preserving delivery history.
