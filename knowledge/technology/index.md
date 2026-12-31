# Technology knowledge

- [Delivery components, skill ownership, and the SDD provider](delivery-components.md)
- [Delivery orchestration, program planning, approval, and requester handoff](delivery-components.md#delivery-orchestration)
- [Development preflight, technical design, and delivery](development.md)
- [Multi-repository change workflow](multi-repo-change-workflow.md)
- [Development materials](develop/index.md) for the technical design template and coding rules
- [Email](user-notify/email.md) and [Slack](user-notify/slack.md) contact guides for decisions that block delivery
- [Verification workflows and source lookup](verification.md)
- [Testing materials](test/index.md) for case libraries, fixtures, environments, and runners
- [Evaluation materials](evaluation/index.md) for replay sources, datasets, runners, and metrics
- [Primary repository inventory](../../repositories/index.md)

Customize the files linked above in the control repository. Each delivery uses the owning control worktree's copy. Add organization or component runbooks under the relevant technology directory, or link to an existing repository or hosted source. Record who maintains it and how to access it through the approved credential store. For development, configure the coding rules and design template under `knowledge/technology/develop/` and link each service's release runbook from [its development guidance](development.md#review-implementation-and-delivery). Add notification guides under `user-notify/` for the organization's supported contact methods.

Plugin packaging, runtime integration, and operational architecture are 待补充.
