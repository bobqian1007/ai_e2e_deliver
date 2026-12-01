# Test Data and Execution

Use temporary Git and OpenSpec workspaces and test doubles for deployments, test runners, or contact tools. Record the canonical skill revisions, initial artifacts, invoked operation, tool calls, and resulting artifacts.

| Case | Fixture and execution | Assertion |
| --- | --- | --- |
| ROUTE-01 | OpenSpec fixture containing a test report with a sentinel. Invoke Verification init twice. | Compare before and after contents. The second invocation creates no files. |
| ROUTE-02 | Change fixture lacking a target and fixtures. Invoke the relevant check entry points. | Snapshot tracked and generated files and record tool calls. No changes or external execution. |
| ROUTE-03 | Approved delivery fixture with completed planning and a recorded scope. Invoke default Delivery with simulated child runners. | Observe the next applicable stage and reuse of the existing artifacts. |
| ROUTE-04 | Normal delivery fixtures with pending and stale approval. Invoke each standalone workflow with a simulated runner. | Runner call count stays zero and the approval blocker appears. |
| ROUTE-05 | Contact fixture with a configured mock destination and no send authorization. Invoke Notification check and run. | External send count stays zero. Run uses the active chat. |
| ROUTE-06 | Disposable target with existing user-owned content and mocked OpenSpec prerequisites. Run Workspace Creator check and then authorized init. | Check leaves the fixture unchanged. Init preserves the existing user content and reports the resulting files and blockers. |
