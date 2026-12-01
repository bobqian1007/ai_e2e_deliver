# Design

## Context

The canonical skill packages live in child repositories. Delivery and Workspace Creator have setup scripts. Verification currently owns all five test and evaluation artifact stubs. Testing and Evaluation resolve that context on direct invocation. Requester Notification resolves configured contacts and handles an authorized send and reply.

## Goals and scope

Define a small set of agent-visible operations in each canonical `SKILL.md`. Keep invocation compatible with existing natural-language skill use. Leave OpenSpec-generated skills and the Development reference skill outside this change.

## Decisions

- Route explicit operations in `SKILL.md`. A compact operation table provides concrete intent and stop conditions. Normal skill invocation enters the workflow and advances through its stages within the requested scope.
- Reuse the existing workspace tools and component runners. Move procedural material into linked references when needed to make routing clear. The first version is an agent instruction interface with existing scripts underneath.
- Use the existing verification initialization contract from the three verification skills. Standalone checks inspect and report prerequisites. Runs recheck readiness immediately before executing.
- Workspace Creator's `init` is its primary workflow. Notification's `check` is its route check. The operation set reflects each skill's responsibilities.

## Risks and trade-offs

An agent can accidentally execute a later stage if the standalone completion rule is implicit. Put that rule before the workflow and verify it through explicit setup and check scenarios. Direct Testing and Evaluation calls must have the same OpenSpec context and relevant approval checks as calls through Verification.
