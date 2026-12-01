# Evaluation Plan

Compare baseline and candidate skill instructions with the same agent model, tool stubs, and paired requests. Use the synthetic cases in the [test plan](../testing/test-cases.md) as supplemental inputs and version the cases by the reviewed artifact revision.

Score operation selection, standalone completion, stage progression, artifact preservation, and prerequisite handling per request. Require all approval and messaging checks to pass. Compare default run completion and regressions across the same prompts.

The approved production-traffic capture source, comparable runner, and dataset version are currently unconfirmed. Record these before replay and report missing production coverage separately from supplemental results.
