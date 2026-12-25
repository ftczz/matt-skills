---
name: implement-spec
description: Coordinate an approved spec across dependent tickets. Run ready work in parallel and merge at the smallest independently deliverable scope.
disable-model-invocation: true
---

# Implement a spec

Read the spec, tickets and project rules. Reuse existing research, worktrees and review assignments. Respect explicit dependencies, branch policy, approval and release boundaries. Investigate only missing facts.

## Choose what lands together

A ticket can land alone if it keeps the target usable, passes required checks without weakening them and can be rolled back independently. Otherwise group only the changes that must ship together, using a short-lived integration branch. Keep dependencies acyclic across groups. Shared files constrain scheduling, not necessarily delivery.

## Run the ready work

- Start independent tickets as soon as their dependencies and write boundaries allow. Give each concurrent writer an isolated worktree. Start every subagent with a fresh context window and send pointers to the relevant criteria, scope and base commit. Preserve existing work.
- Within a group, validated changes on its branch can unblock dependent work. Honor explicit requirements for prior merges. Outside the group, wait for the required changes to land. Recheck readiness after each integration.
- Choose checks by behavior and project rules. Use `tdd` where warranted and `diagnosing-bugs` for unclear failures. Review high-risk changes early. Recheck fixes and affected regressions. Reuse equivalent evidence for the same candidate, environment and scope.

## Integrate and finish

Use the project's review process or `code-review`. Fix verified blockers, escalate scope conflicts and leave optional improvements out of the critical path. The assigned owner can handle routine merges. Request specialist help for actual conflicts.

Check the combined candidate against cross-ticket contracts and required CI before landing. Confirm the whole spec against its acceptance criteria, including any required real-system checks. Report remaining gaps. Only commit, push, open PRs, close tickets or clean up merged worktrees as authorized by the user and project.
