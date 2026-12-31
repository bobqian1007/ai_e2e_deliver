## Context
OpenSpec tracks one change at a time. The program needs to outlive individual archives.
## Goals / Non-Goals
Coordinate delivery through durable records. Exclude a new scheduler, provider and mandatory integration branch.
## Decisions
Keep planning guidance and templates in the orchestrator. Maintain an independent source ID register so omitted requirements are detectable. Keep approval history with the plan and execution evidence with each change.
## Risks / Trade-offs
Markdown parsing needs fixed headers and unambiguous lists. Fail closed on malformed tables. Serialize edits to shared records and reconcile evidence before resuming. A checker cannot assess whether an outcome is useful, so retain human review.
