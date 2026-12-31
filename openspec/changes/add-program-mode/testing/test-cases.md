# Test Cases
Issue #13 and the three delta requirements apply throughout.
- T1 new, routing. Present two outcomes and a blocked variant. Verify a mapped plan with a thin releasable first path and no execution. Repeat from normal planning and check preserved evidence.
- T2 new, plan validation. Check valid files then mutate each defect independently. Require nonzero exit and offending IDs for each invalid plan.
- T3 new, governance. Approve only the plan. Verify normal execution waits. Approve S1 separately, exercise and disable its path without S2. Confirm backlink and regression evidence.
- T4 new, governance. Change S2 locally then revise its shared contract. Check local review first, then affected closure only. Independent S3 stays approved.
- T5 new, resume and acceptance. Restart from three files, find the next action, deny completion on a failed regression or missing measure, then verify final coverage and report.
- T6 regression, existing selected approval workflow. Compare bounded simple and unclear small requests and rerun existing guidance tests. Preserve gates and avoid program files.
