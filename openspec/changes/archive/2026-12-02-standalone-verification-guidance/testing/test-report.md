# Test Report

Pass on 2026-12-02. Tested ai-e2e-skill revision `c30f6696647a1dae871876e6d602c4903032ba71` in a local disposable OpenSpec workspace using OpenSpec 1.17.0 and Node 22.23.2.

Command `node --test tests/openspec-guidance.test.cjs`.

| Case | Result | Evidence |
| --- | --- | --- |
| GUIDANCE-01 | Pass | Tasks included planning artifacts. Apply and archive included both reports. |
| GUIDANCE-02 | Pass | The config.yml fixture retained local settings, comments, and guidance. Repeat setup was byte-identical. |
| GUIDANCE-03 | Pass | Syntax and type errors returned a failure with the original file intact. |

The pre-implementation suite failed because the merger entry point was absent. The implemented suite passed 3 of 3 tests. The control change passed strict OpenSpec validation. No service deployment applies.
