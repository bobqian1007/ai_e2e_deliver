# Skill material discovery verification

## Automated checks

- Strict OpenSpec validation passed for `configure-skill-materials`.
- Skill Creator validation passed for AI E2E, Verification, Testing, and Evaluation.
- A temporary Git workspace verified that read-only discovery creates no indexes, fresh initialization copies both bundled indexes, and repeated initialization preserves the organization's custom testing index and legacy verification notes while filling the missing evaluation index.
- A temporary linked worktree verified that initialization writes into the owning checkout. An index symlink outside that checkout caused initialization to fail before seeding either index.
- Local source-guide and canonical skill links resolved. The tracked and bundled index contents matched.

## Source lookup review

| Scenario | Reviewed behavior |
| --- | --- |
| Component and default entries both provide cases | The component case-library link takes precedence. Unspecified materials, such as a shared runner, use the applicable default. |
| An older workspace has no evaluation index | Evaluation follows the shared lookup to existing verification notes and documented repository benchmarks. |
| A required configured runbook is inaccessible | Readiness identifies the affected prerequisite and source. Independent preparation can continue. |
| Testing or Evaluation is triggered directly | Both reference the same source lookup and continue to use Verification's existing readiness and approval checks. |

These checks cover bootstrap and the documented lookup instructions. No hosted integrations, service tests, or traffic replay were exercised.

## Development materials follow-up

- The preflight regression check initially selected the old layout with both layouts populated. It passed after the update and selected the new template and nested project rules.
- Preflight also passed with the old rules and template when no new override files existed. A blank preferred template produced a specific readability error. Without either override, preflight used the OpenSpec template.
- Bootstrap created a missing development guide and preserved an existing guide. The earlier verification index checks still passed. Both skill files and the matched control and bundled schema passed validation.
