# Multi-repository change workflow

The control repository owns shared knowledge, OpenSpec history, and cross-repository coordination. Child primary checkouts are read-only analysis sources and origins for change worktrees. Resolve their paths from the primary control checkout using the [repository inventory](../../repositories/index.md).

When using `develop-skill`, run its preflight before planning and in the new control worktree before drafting artifacts. [Development preflight](development.md#workspace-preflight)

1. Choose a change ID and record the control base branch and exact commit. Check that the change branch and worktree path are available, then create the dedicated control branch and worktree using the conventions in [AGENTS.md](../../AGENTS.md).
2. In the control worktree, use OpenSpec to review requirements, inspect primary child checkouts, assess impact, and document the proposal, specifications, technical design, acceptance criteria, and tasks. Use [the verification skills](verification.md) to draft test cases once requirements are ready and prepare execution after technical design.
3. Review the design and confirm which child repositories need changes and why. Create child development worktrees only after this review and only for the approved repositories. For a bounded simple request handled by `ai-e2e-skill`, the delivery request authorizes an agent design and scope review unless a separate permission or unresolved decision requires the requester. For normal requests, obtain the requester's explicit approval of the technical design, test cases, test data, and any applicable evaluation plan before creating child development worktrees, implementing, or executing tests. Record the reviewed package and decision in `delivery.md`. [Delivery orchestration](delivery-components.md#delivery-orchestration)
4. Resolve each child's exact base commit and branch name. Use the shared change ID and the child's own branch convention. Confirm the worktree path under the change control worktree's ignored `repositories/` area, or another approved location. Record the mapping in the OpenSpec design or a linked change document before implementation.
5. Implement in the relevant change worktrees. Return to design review if another child is affected. Run the selected [verification workflows](verification.md) against the implemented change. Verify relevant interfaces, data or event contracts, rollout order, and repository-specific tests. Evaluate any agent or algorithm impact.
6. Record commits or pull requests, verification reports, and integration status in the control worktree. Archive after required work is complete or explicitly deferred. Worktree removal requires separate authorization and a clean-state check.

| Repository | Role and OpenSpec tasks | Base branch and commit | Change branch | Worktree path | Status | Evidence |
| --- | --- | --- | --- | --- | --- | --- |
