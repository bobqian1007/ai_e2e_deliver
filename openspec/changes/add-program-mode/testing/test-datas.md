# Test Data and Execution
Use disposable local copies with Python 3, Node and OpenSpec 2.3.0. No network or production writes.
- T1–T5 fixture v1. R1 export one local order as CSV, R2 add another channel pending a format decision, R3 show independent order count, R4 defer scheduling, R5 reject billing. S1 owns CSV v1, S2 depends on S1, S3 independent. Input order 7 with total 12. Require CSV row 7,12 and count 1. Disable export and confirm count remains available. Recheck export after each subsequent slice.
- T2 from orchestrator checkout run python3 scripts/check_program.py <fixture-dir> on a clean copy per case. Expect 0 on valid input. Remove R1 mapping, add S1 dependency on S2, reference S9, duplicate S1, corrupt a header or blank S2 acceptance. Expect failure identifying each defect.
- T3–T5 use staged approval transcripts in a sandbox. Restart after S1 with S2 blocked and S3 ready. Expect S3 next. Change S2 wording then CSV field order. Only the latter affects S1 too. Inject wrong CSV then restore. Check failed and passing reports against the source register.
- T6 run node --test tests/*.test.cjs in ai-e2e-skill and openspec validate --all --strict in the control worktree. Expect zero failures. Use evaluation prompts for routing.
Record revisions, commands and outputs before discarding temporary fixtures.
