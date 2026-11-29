# Tasks

## 1. Verification workflows

- [x] 1.1 Add the verification entry point and check handling of deterministic-only, evaluation-only, mixed, and non-behavioral changes.
- [x] 1.2 Add the testing workflow and check artifact staging with requirements available before technical design.
- [x] 1.3 Add the evaluation workflow and check paired replay, supplemental datasets, and reporting with missing replay evidence.

## 2. Knowledge and verification

- [x] 2.1 Document case and dataset lookup and runbook conventions, and verify local documentation links.
- [x] 2.2 Validate the three skill files and the OpenSpec change, and record the verification evidence.

## Verification evidence

- Reviewed the written workflows against deterministic-only, evaluation-only, mixed, and documentation-only changes. Checked that repeated initialization preserves existing artifacts.
- Walked through requirements without technical design, failed assertions, a paired benchmark, and a replay blocker with supplemental local data. Checked that pending or partial evidence cannot produce a pass.
- Skill Creator validation passed for all three entry points. Local links resolve, and strict OpenSpec validation passed.
- Execution against a service or traffic backend requires component-specific configuration and was outside this change.
