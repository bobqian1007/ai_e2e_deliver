# Delivery record

- Mode is normal. The change introduces a cross-repository invocation contract across six independently maintained skills.
- Control base is `baeb3545af22a532783e96696d047710c8fdd021`. Control branch is `sdd/skill-operation-entrypoints`.
- Review package includes [technical design](tech-design.md), [test cases](testing/test-cases.md), [test data](testing/test-datas.md), and [evaluation plan](evaluation/evaluation-plan.md).
- Approved by the requester in the active chat on 2026-12-01 with the reply `approve`. Approval applies to the six child repositories and the review package digests below.

## Review package SHA-256

```text
1ae5912d8c918e71310c9df5b570e2e079070cdeecf18f222029745235d0ede7  tech-design.md
669b0743014bf96c586a2801b249f626fb3500801a7149845b916a85ca2f9f42  testing/test-cases.md
0c9b94c5b8f09ba03a52b0b800bd3a87bfeb7eddea50b79da1c1c37378f73fe9  testing/test-datas.md
94751bf9115474e985009871351e7e3c74ca8009c888a6ab2af83947f0a5a92d  evaluation/evaluation-plan.md
```

## Child worktree mapping

| Repository | Base from origin/main | Branch | Path from control worktree | Responsibility |
| --- | --- | --- | --- | --- |
| ai-e2e-skill | `785b7e0f589f2992288f30232f367bb2c393e6b3` | `sdd/skill-operation-entrypoints` | `repositories/ai-e2e-skill` | Delivery routing and setup |
| aicoding-workspace-skill | `f219d95064239cf3dba4e43f676145370260fb4e` | `sdd/skill-operation-entrypoints` | `repositories/aicoding-workspace-skill` | Workspace initialization and readiness |
| verification-skill | `3db999b451dedbe4b014562809bf355d756a2b9e` | `sdd/skill-operation-entrypoints` | `repositories/verification-skill` | Shared verification operations and execution gate |
| testing-skill | `1bfce343f55f086620f0f3d77f0b11ea63a0f3e8` | `sdd/skill-operation-entrypoints` | `repositories/testing-skill` | Deterministic testing routing |
| evaluation-skill | `43c1259f963cb748499525bb278359acc1afb4cb` | `sdd/skill-operation-entrypoints` | `repositories/evaluation-skill` | Comparative evaluation routing |
| user-notify-skill | `5fefcfa49486c394215fbe8bfb38915814de7e3b` | `sdd/skill-operation-entrypoints` | `repositories/user-notify-skill` | Contact readiness and notification workflow |

## Pull requests

| Repository | Pull request | Child revision |
| --- | --- | --- |
| ai-e2e-skill | [#2](https://github.com/bobqian1007/ai-e2e-skill/pull/2) | `896b159d37307f1cdffae00c552130dff6a9a38d` |
| aicoding-workspace-skill | [#1](https://github.com/bobqian1007/aicoding-workspace-skill/pull/1) | `49a0f8cb95d4c5652a50ee45e46ae7546435a4c0` |
| verification-skill | [#1](https://github.com/bobqian1007/verification-skill/pull/1) | `29e90dcba80045c7a5e8774bf38b9cbd502a63f2` |
| testing-skill | [#1](https://github.com/bobqian1007/testing-skill/pull/1) | `f191a71f011029437c463bd81e65a974271636df` |
| evaluation-skill | [#1](https://github.com/bobqian1007/evaluation-skill/pull/1) | `173f0424e90b5bf3702bc85b028025c9dccb1565` |
| user-notify-skill | [#1](https://github.com/bobqian1007/user-notify-skill/pull/1) | `e3ce94bca744c9aa0dd4bcd958fc6fea258f9a12` |
