# Design

## Context

The control repository exposes workspace skills under `.agents/skills/` and stores OpenSpec artifacts alongside each change. The control worktree uses `sdd/add-verification-skills`, based on `main` at `8b1b415932e077f89afb6eb7a28186ac83497d20`. This change affects only the control repository.

## Goals / Non-Goals

**Goals**

- Produce test and evaluation artifacts that survive archiving and support regression checks in future changes.
- Support early case design, targeted execution, and evidence-based verdicts.

**Non-Goals**

- Provision a traffic source, test environment, hosted case manager, or evaluation runner.
- Add a schema dependency or automatic SDD execution.

## Decisions

- Use `verification-skill` as the entry point, with `testing-skill` and `evaluation-skill` as focused workflows. Each can be invoked directly for scoped work.
- Initialize both artifact directories on first invocation. A report distinguishes pending, blocked, not applicable, pass, and fail. Initialization adds missing files and leaves existing work intact.
- Use the PRD or the OpenSpec proposal and specs as requirements. Use the schema's technical design artifact, `tech-design.md` where present and `design.md` where it is the technical design.
- Compare baseline and candidate in the test environment on a fixed replay dataset and predefined thresholds. Use local cases to supplement replay coverage. Keep raw inputs and outputs in the approved data store.
- Use versioned OpenSpec change history as the default local test-case library. Technology knowledge records the lookup path and component-specific backend and access details as they become available.

## Risks / Trade-offs

- Missing provider configuration can block execution. Each workflow reports missing prerequisites while allowing case design and other independent work to continue.
- Changing benchmark inputs or model settings can make runs incomparable. The benchmark records versions, configuration, sample coverage, and the comparison rules before execution.
