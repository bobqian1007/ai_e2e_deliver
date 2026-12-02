# Technical design

## Summary

Expose verification planning, execution, and archive checks through OpenSpec project guidance for ai-e2e-skill issue #5.

## Current behavior and constraints

Setup already resolves the control worktree and local OpenSpec root. OpenSpec reads either config extension, giving config.yaml precedence. Its guidance is advisory. The review gate continues to govern normal delivery.

## Proposed design

Ship the three guidance lists in the workspace asset. Call a Node helper from setup after provisioning OpenSpec, using the YAML parser bundled with the documented npm distribution. Edit the YAML document so existing entries, order, and comments survive. Append missing entries, reject incompatible types before writing, and leave the file byte-identical on a second run.

## Affected repositories and contracts

The ai-e2e-skill repository owns the setup step, asset, merger, and regression tests. OpenSpec retains its existing CLI and artifact graph. The control worktree holds this design and evidence.

## Acceptance and test plan

Run repeatable local fixtures for minimal and customized config, repeat setup, malformed input, and OpenSpec instructions for tasks, apply, and archive. Check that local guidance stays in those instructions.

## Rollout and rollback

After updating the skill, run its workspace initialization. Revert the setup change and remove the seeded list entries from any already updated project config to roll back.
