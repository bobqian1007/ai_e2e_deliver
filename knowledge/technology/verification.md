# Verification

Start with [verification-skill](../../.agents/skills/verification-skill/SKILL.md) for an OpenSpec change. It coordinates [deterministic testing](../../.agents/skills/testing-skill/SKILL.md) and [agent or algorithm evaluation](../../.agents/skills/evaluation-skill/SKILL.md).

## Route and run verification

Initialize missing artifacts in both directories of the owning OpenSpec change. Preserve existing content when the workflow runs again. Select testing for deterministic behavior, contracts, or integration changes. Select evaluation for changes to agents or algorithms, including prompts, models, tools, retrieval, and ranking. Use both when both apply, and record the reason in each report for any workflow marked `Not applicable`. [Current requirements](../../openspec/specs/change-verification/spec.md)

| Artifact | When to fill it |
| --- | --- |
| `testing/test-cases.md` | Once the PRD or OpenSpec requirements are ready, record new and impacted regression cases. |
| `testing/test-datas.md` | Once technical design is ready, map case IDs to fixtures, setup and cleanup, the test target, commands or API calls, and assertions. |
| `testing/test-report.md` | Record the tested revision, environment, actual execution, per-case outcomes, and evidence or blockers. |
| `evaluation/evaluation-plan.md` | Before execution, identify baseline and candidate, test target, datasets, coverage, metrics, and acceptance thresholds. |
| `evaluation/evaluation-report.md` | Record run and dataset IDs, baseline and candidate values, deltas, thresholds, and evidence or blockers. |

Confirm the target, dependencies, access, and required fixtures or datasets before execution. Replay the same versioned production-traffic inputs against the baseline and candidate in the test environment. Run supplemental local datasets with the same paired comparison and record missing required replay evidence. Use `Pass` only when all required workflows have passing evidence for the current revision or build.

The archived change records workflow walkthroughs, artifact preservation checks, and strict OpenSpec validation. Service execution and traffic replay require the component setup described below. [Archived verification evidence](../../openspec/changes/archive/2026-11-29-add-verification-skills/tasks.md)

## Find and save test cases

The default local case library is versioned in the control repository. Save cases with stable IDs in `openspec/changes/<change-id>/testing/test-cases.md`. After archiving, find them at `openspec/changes/archive/<archive-dir>/testing/test-cases.md`. From the control checkout, search active and archived cases by requirement, component, or known ID.

```sh
rg -n -g test-cases.md '<case-id-or-component>' openspec/changes
```

Link a reused case by ID and source path in the new change's case file. Add a revision when a fixed historical version matters. Keep executable repository tests in their existing suites and reference their paths and commands from the change. For a hosted case library, follow the component's access runbook to search, save, or update cases and record its project or suite and case ID or URL in the change.

## Find evaluation datasets and runners

Keep the benchmark definition, metrics, thresholds, and dataset references in the change's `evaluation/evaluation-plan.md`. Keep the verdict and run references in `evaluation/evaluation-report.md`. Both move into the change archive together. Reuse a dataset by immutable ID or revision. For a local dataset, record its repository-relative path and revision, or its managed filesystem location and checksum. Keep captured traffic and protected data in their designated storage.

## Component metadata

Add a row for each verified component and link its maintained runbooks. A hosted runbook describes the owner, access method and required role, authentication setup by reference, and how to query or save cases or fetch an immutable replay snapshot. An execution runbook identifies the test target, health check, supported tools and commands, and required dependencies. For replay, include sampling and sanitization instructions and the test-environment replay command. Keep credentials in the environment's documented credential store.

| Component | Test-case library and access | Test environment and tools | Traffic and local datasets | Replay runner and metrics |
| --- | --- | --- | --- | --- |
| Component-specific integrations | 待补充. The component owner supplies the suite path or hosted access and publication runbook. | 待补充. The service owner supplies the environment runbook. | 待补充. The data owner supplies the replay source and dataset access runbook. | 待补充. The component owner supplies the runner and benchmark runbook. |
