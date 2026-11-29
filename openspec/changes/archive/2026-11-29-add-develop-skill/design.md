## Context

The control workspace uses OpenSpec 1.17.0, which supports project-local schemas and resolves each artifact to an output path inside its change. The bundled `spec-driven` schema already generates `design.md` for implementation decisions. See [proposal.md](proposal.md) for the change scope.

## Decisions

- Fork the installed `spec-driven` schema as `develop-driven`. Add `tech-design` after specifications and design, make tasks depend on it, and check it explicitly in apply requirements. The separate schema name preserves the schema recorded by existing changes.
- Resolve the optional custom outline from the control worktree. OpenSpec resolves schema templates within the schema directory, so the artifact instructions direct the author to the workspace override and provide the default via the CLI.
- Keep the canonical workflow in a local child Git repository. A tracked workspace entry point reads the child skill from the registered primary checkout, including when invoked from a linked worktree.
- Use a single indexed coding-rules directory for workspace rules. Apply rules by service or language scope alongside child-repository guidance.
- Provision the new skill repository with its initial commit. Future changes to that repository follow the reviewed child-worktree process. The existing OpenSpec and workspace-creator repositories were inspected for integration.

## Change mapping

| Repository | Role | Base | Branch | Worktree or initial checkout |
| --- | --- | --- | --- | --- |
| Control | Schema, configuration, knowledge, discovery | `main` at `8b1b415932e077f89afb6eb7a28186ac83497d20` | `sdd/add-develop-skill` | `../ai_coding_e2e-worktrees/add-develop-skill/` |
| develop-skill | Canonical development skill | New repository | `main` | `repositories/develop-skill/` in the primary control checkout |

## Risks and rollout

A local-only skill checkout is available on this machine. Record its source status in the inventory so another checkout can be provisioned explicitly. Compare the fork against its upstream schema when upgrading OpenSpec. Service releases use the target's existing deployment and rollback procedures.

## Verification

- OpenSpec 1.17.0 validated the local schema and the change. An isolated change verified that OpenSpec selects the development schema, resolves the default template and output, and blocks apply until the technical design exists. The custom-template path was exercised with a temporary outline.
- Both skill entry points passed YAML frontmatter checks. The child repository was created on `main` at `c9e0591c87c3067740c39ff186d51bdc6ee7fc7f`.
- This change ships skill instructions and workspace configuration. It has no service deployment target.
