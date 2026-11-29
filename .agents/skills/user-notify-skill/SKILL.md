---
name: user-notify-skill
description: Notify the requester through a configured external contact method when an AI E2E delivery task needs their decision, approval, or missing information to proceed. Use it when an in-chat question could be missed and the workspace's contact guides may provide an authorized way to reach them.
---

Run `git rev-parse --path-format=absolute --git-common-dir` from the control checkout or linked worktree. The parent of the returned `.git` directory is the primary control checkout.

Read and follow `repositories/user-notify-skill/SKILL.md` from that primary checkout. Use the contact guides from the control checkout or worktree where the task is running. If the child checkout is missing, report the inventory entry and missing path, then ask the requester in the active task.
