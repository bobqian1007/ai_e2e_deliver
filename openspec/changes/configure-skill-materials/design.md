# Design

Use `knowledge/technology/test/index.md` and `knowledge/technology/evaluation/index.md` in the owning control worktree as the lookup points. Each index can link to shared or component-specific runbooks, including accessible sources outside the control repository. A documented component entry takes priority over a documented workspace default. Unconfigured entries fall back to `knowledge/technology/verification.md` and existing repository evidence. Treat configured but inaccessible sources as missing prerequisites for the affected operation.

Keep the existing OpenSpec artifact layout and execution gates. The organization can change links, tools, and source locations by editing knowledge files. No new configuration parser is required. Delivery setup seeds missing starter files and keeps older workspaces usable without them.
