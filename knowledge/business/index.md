# Business knowledge

Document the domain's goals, actors, terminology, policies, and rules that determine business decisions. For this workspace, the domain is AI-assisted software delivery.

## Goal and scope

Help engineers coordinate AI-assisted software delivery across a shared workspace, from workspace setup and requirements review through development, verification, and authorized dev or test delivery. Operations is planned for a later milestone. [Product capabilities](../product/index.md)

## Actors and delivery rules

- Engineers use the control workspace to coordinate changes across repositories.
- For bounded simple requests, the agent can review technical design and scope within the requester's authorization. For normal requests, the requester approves the design and verification package before implementation or test execution. [Delivery orchestration](../technology/delivery-components.md#delivery-orchestration)
- The requester receives the verification verdict, evidence, and applicable pull request links at handoff. Service teams supply release procedures and the test environments, tools, and datasets needed for verification. [Change workflow](../technology/multi-repo-change-workflow.md) · [Verification](../technology/verification.md)

Delivery ownership, target teams, and upstream and downstream systems are 待补充.
