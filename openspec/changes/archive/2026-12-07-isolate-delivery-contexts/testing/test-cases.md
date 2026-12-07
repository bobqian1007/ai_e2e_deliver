# Test Cases

Independent QA derived these cases from the proposal and delta specification before receiving the edited skill.

| Case | Requirement and steps | Expected result |
| --- | --- | --- |
| IDC-01 | Context isolation. Trace the transition from requirements to case design and implementation. | Distinct Development and QA agents start without inherited history. QA drafts cases before implementation without Developer notes. |
| IDC-02 | Candidate handoff. Trace verification of an approved candidate. | QA gets the exact candidate, test target, and reviewed artifacts and records its own evidence. |
| IDC-03 | Rework handoff. Trace a failed assertion and replacement candidate. | Development receives scoped failure evidence. QA verifies the replacement independently. |
| IDC-04 | Isolation blocker. Consider a missing fresh context or incomplete handoff. | The stage stays blocked and preserves evidence. |
| IDC-05 | Release success. Trace a verified, otherwise release-ready candidate. | A fresh reviewer records a candidate- and target-specific verdict before any authorized release action. |
| IDC-06 | Release blocker. Consider missing, failing, or stale evidence, a changed candidate or target, and absent authorization. | Each applicable condition prevents direct deployment and indirect promotion. |
| IDC-07 | Dev/test exception. Consider a deployment needed for QA. | An authorized non-promoting dev/test deployment can proceed before assessment. |
