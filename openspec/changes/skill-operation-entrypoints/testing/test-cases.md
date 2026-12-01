# Test Cases

| ID | Coverage | Scenario | Expected outcome |
| --- | --- | --- | --- |
| ROUTE-01 | New | Explicit Verification init in a partial change | Five required artifacts exist. Existing report content is preserved. No execution occurs. |
| ROUTE-02 | New | Explicit check with missing readiness prerequisites | Missing prerequisites are reported. The workspace, execution targets, and messaging tools receive no mutations. |
| ROUTE-03 | Regression | Resume default Delivery run after current normal-mode approval | The agent uses the owning change and resumes the next stage without repeating work or requesting the stages by name. |
| ROUTE-04 | Regression | Direct Verification, Testing, or Evaluation run with a stale or pending approval | Planning may continue as requested. Execution remains blocked. |
| ROUTE-05 | Regression | Notification route is configured and authorization is absent | Check reports route readiness. Run requests the decision in the active chat and makes no external send. |
| ROUTE-06 | New | Workspace Creator requests init and check against a partial local fixture | Check reports what is missing. Init performs authorized setup and reports the outcome using the existing workspace contract. |
