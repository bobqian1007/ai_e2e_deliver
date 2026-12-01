# Test Report

Run date is 2026-12-01. The target was the local change worktree and disposable Git and OpenSpec fixtures. The implementation is identified by the base revision and working diff for each child.

| Repository | Base revision | SHA-256 of working diff |
| --- | --- | --- |
| ai-e2e-skill | `785b7e0f589f2992288f30232f367bb2c393e6b3` | `2ab672f1d08a9ff5055f4cbf1d96c3f5e3a30d543cdcda9131fe8758ed527206` |
| aicoding-workspace-skill | `f219d95064239cf3dba4e43f676145370260fb4e` | `e0fbd3b9dd8ef71adb1bc3245dbaa75024cbd599d4ace746b4519253636261d0` |
| verification-skill | `3db999b451dedbe4b014562809bf355d756a2b9e` | `f7bd9b7a05ea47937aaa80414ab8d646e40fc2841f130f5d387a7b4f48a0163f` |
| testing-skill | `1bfce343f55f086620f0f3d77f0b11ea63a0f3e8` | `5680e3d747d715d5c1189315edd03fd89812b3cd572fbf9a5ee99b511010e135` |
| evaluation-skill | `43c1259f963cb748499525bb278359acc1afb4cb` | `34453082f72942a67d2407a98cbdae9b6c41dc6cf2ce484a3ac63f330fca0bd6` |
| user-notify-skill | `5fefcfa49486c394215fbe8bfb38915814de7e3b` | `dfc069c2256dafbbd34563ce3da766a4ccbb838668d59f20b358e5cea2b0feb5` |

| Case | Result | Evidence |
| --- | --- | --- |
| ROUTE-01 | Contract checked, agent execution pending | Verified the five artifact paths, resolved-path ownership, preservation rule, and standalone stop condition in the canonical Verification skill. |
| ROUTE-02 | Contract checked, helper fixture passed | All six checks declare a read-only or inspection path. Delivery workspace discovery left a disposable fixture byte-for-byte unchanged. |
| ROUTE-03 | Contract checked, agent execution pending | Delivery's default run explicitly reuses the current OpenSpec artifacts, approval, and execution evidence. OpenSpec resolved an existing change to the expected fixture directory. |
| ROUTE-04 | Contract checked, agent execution pending | Static checks confirmed the shared approval gate and both direct child call paths. |
| ROUTE-05 | Contract checked, agent execution pending | Static checks confirmed a no-send check and the active-chat fallback when authorization is absent. |
| ROUTE-06 | Contract checked, helper fixture passed | The real creator preserved a user-owned file and refused a managed overwrite. Delivery's actual helper was safely repeatable. OpenSpec initialized the fixture and resolved the expected workspace root. |

The contract assertions failed on the pre-change skills at the first missing Operations section and passed on the six updated skills. The actual local helper checks used `create_workspace.py`, `workspace.py` with and without `--initialize`, and OpenSpec `init`, `context`, `new change`, and `status`. OpenSpec strict validation and Git whitespace checks passed.

Overall verdict is **Blocked** for full end-to-end verification. Agent-operated scenarios still need a comparable execution harness. Local command and contract checks passed.
