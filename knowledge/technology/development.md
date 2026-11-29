# Development delivery

Start with the [development skill entry point](../../.agents/skills/develop-skill/SKILL.md). The control workspace owns the [development requirements](../../openspec/specs/development-delivery/spec.md), [archived design](../../openspec/changes/archive/2026-11-29-add-develop-skill/design.md), and [`develop-driven` schema](../../openspec/schemas/develop-driven/schema.yaml). The [repository inventory](../../repositories/index.md) locates the canonical `develop-skill` checkout, which owns `SKILL.md` and `scripts/check_environment.py`.

## Workspace preflight

Run the preflight from the control checkout or worktree before planning and again from a newly created control worktree before drafting artifacts. Pass `--change <id>` when resuming so it checks the change's recorded schema. From the primary checkout, run:

```sh
python3 repositories/develop-skill/scripts/check_environment.py
```

From a linked control worktree, use the script's absolute path in the primary checkout. The script checks the workspace files, OpenSpec's resolved planning root, the schema and apply gate, readable [coding rules](coding-rules/README.md), and the [technical design template](templates/README.md). Without a change ID, it probes the configured schema in a temporary directory. The current workspace uses the default template and contains no project rule files beyond the coding-rules README.

## Review, implementation, and delivery

1. Write `tech-design.md` after the proposal, specifications, and design. It gates both task planning and apply. Use the owning worktree's optional template override or the resolved OpenSpec default. Review the affected repositories, contracts, acceptance checks, rollout, and rollback. [Schema](../../openspec/schemas/develop-driven/schema.yaml)
2. Create or reuse worktrees for the reviewed child repositories and record their exact bases, branches, paths, and responsibilities. For testable behavior changes, capture the expected unit-test failure, implement the change, and rerun the test and relevant integration checks. [Multi-repository workflow](multi-repo-change-workflow.md)
3. Use the service's documented release procedure for the authorized dev or test target. Record the environment, deployed revision, run or release reference, and smoke-check result. If deployment prerequisites are missing, record the blocker and retain the implementation verification evidence. [Development requirements](../../openspec/specs/development-delivery/spec.md)
