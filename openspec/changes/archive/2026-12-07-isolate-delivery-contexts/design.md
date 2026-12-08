# Design

The orchestrator owns stage sequencing, approval, and the release decision. Development and QA receive fresh contexts and artifact allowlists. QA plans before implementation and can carry its own planning context into execution. The release reviewer receives a fresh context with read-only access to the reviewed change, the candidate, the verification reports, and the rollout and rollback guidance. The reviewer writes an assessment for the exact candidate and target.

Keep existing authorized dev/test delivery available when verification needs it. Any action that can promote to the release target requires current verification and a clear risk verdict. New candidates or material changes to review inputs require a fresh assessment. This isolates conversation history while retaining the shared worktree and its existing permissions.
