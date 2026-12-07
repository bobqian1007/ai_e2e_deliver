# Test Data and Execution

For IDC-01 through IDC-07, use the approved proposal and delta specification as requirements and the three edited child skill documents as the local candidate. Use a fresh Codex QA subagent for case design, then hand off the skill paths, base revision, and file digests. Compare the instructions against each scenario and record the observed path. Use a read-only walkthrough for release and pipeline branches.

Run the existing OpenSpec guidance regression checks with `node --test tests/openspec-guidance.test.cjs` from the candidate skill checkout and validate the change with `openspec validate isolate-delivery-contexts --strict` from the control worktree. Both runs use the installed OpenSpec 1.17.0 CLI.
