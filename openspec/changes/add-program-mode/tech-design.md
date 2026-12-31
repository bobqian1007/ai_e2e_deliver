# Technical design for issue #13
## Summary
Let requesters approve an ordered plan and release the first useful outcome while later details remain open.
## Current behavior and constraints
[Current spec](../../specs/sdd-delivery-orchestration/spec.md) and ai-e2e-skill/SKILL.md define simple and normal review. Keep those gates intact. OpenSpec 2.3.0 previously tolerated a sample programs directory during list and validation.
## Proposed design
1. Before allocating a change, look for an existing program. Route separate outcomes, multiple releases, coexistence or excessive review size to program. Above three repositories, three capabilities or fifteen tasks, assess reviewability and record why. Clarify small rough work in normal. On promotion retain the old change as linked planning evidence and suspend execution.
2. Under openspec/programs/<id>/ in the control repository, program.md lists source IDs, goals, actors, rules, exclusions, measures, flows, owners, repositories, external dependencies and versioned contracts. decisions.md records global blockers, slice blockers, safe assumptions, time-boxed feasibility decisions and approvals. Resolve global blockers before committing the plan.
3. slices.md tracks ordered IDs, outcome, requirement IDs, dependencies, repositories, mode, change ID, status, acceptance, rollback, contract references, evidence and next action. Include explicit deferred/rejected IDs with reasons. Use comma-separated IDs and dash for none. Check coverage against program.md, unknown IDs, duplicate identities, cycles and empty acceptance before review and after edits.
4. Prioritize observable outcomes, thinnest risky end-to-end path, one domain owner, contracts at first use, isolated migration risk and main path before variants, in that order. Allow independently testable enabling work for two or more consumers. Use expand/migrate/contract. Merge inseparable work or split oversized outcomes. Require independent release and rollback, settled blockers, accepted dependencies and reviewable scope before delivery.
5. Bind requester approval to goals, exclusions, order, scope, contracts and assumptions. Detail only the next one or two slices. Each uses its own standard worktree, change and delivery.md backlink. Parallel work requires settled contracts and disjoint edits. Keep one program record owner. Resume by reconciling slices.md with decisions and linked evidence.
6. Recheck contract versions before development. Pause affected owners, consumers and dependent work on contract, goal or committed scope changes. Record impacted IDs and obtain renewed plan approval plus any changed slice reviews. Preserve unrelated decisions. Local changes reopen only their own gate.
7. After each slice run local checks and the growing end-to-end suite. Link results, learning and replanning decisions. Record final acceptance in program.md with measures, regression verdict and all dispositions.
## Affected repositories and contracts
Proposed main bases and responsibilities for branch sdd/add-program-mode under repositories/<name> in this worktree, subject to revision confirmation before implementation.
- ai-e2e-skill 64391a97c32169d07552805cfb0f0e07bc25b379 owns routing, reference, templates, Python checker and tests.
- develop-skill 3743b2765671620f3068f48984d7b4f286ff7fd4 reads the backlink and checks contracts before edits.
- verification-skill 35c31e1f92bd92ca0842082be2772b1daf4c4ea6 maintains regression and acceptance evidence.
- Control owns specs and knowledge. Existing standalone changes need no migration.
## Acceptance and test plan
See [cases](testing/test-cases.md), [fixtures](testing/test-datas.md) and [paired evaluation](evaluation/evaluation-plan.md). Use isolated local workspaces.
## Rollout and rollback
Enable readers before routing. Prefer independently reversible mainline changes with flags where needed. Smoke check standalone and program paths. On failure suspend active programs, restore prior skills in reverse order and retain records for recovery.
