## What it does

`implement-spec` coordinates a [spec](https://www.aihero.dev/ai-coding-dictionary/spec) across dependent tickets. A ticket determines who can work on a change. The smallest change that can land and roll back safely determines what merges together.

## When to reach for it

Invoke `/implement-spec` explicitly when a spec has approved tickets and you want coordinated delivery. For a single ticket use [implement](https://aihero.dev/skills-implement).

## Prerequisites

Make the spec, ticket dependencies and project rules available. Use the existing tracker and workspaces.

## The ready frontier

Independent writers can start in parallel when their prerequisites are available and their write scopes do not overlap.

| Situation | Action |
| --- | --- |
| A ticket leaves the target usable and can pass checks and roll back alone | Land it as soon as it meets the project gates. |
| A service and UI must both change to satisfy a shared contract | Integrate the two on a short-lived branch. Let the UI use the verified service revision there, then check the combined result. |
| Two tickets edit one file but can ship independently | Sequence the edits. Each can still land separately. |

## Common questions

**Must all tickets wait for the slowest one?**

Only work with an unmet prerequisite waits. Respect explicit merge requirements. A ticket may remain open for release acceptance even after its implementation is available to other work.

**Does the coordinator start another round of reviews?**

Reuse applicable reviews, check risky changes early and examine the combined behavior. Changed inputs or a different merged tree may require new checks.

## It's working if

- Independent work proceeds while coupled changes are being integrated.
- Required checks still cover the real interface when changes land.
- The report distinguishes merged code from outstanding acceptance work.

## Where it fits

[to-tickets](https://aihero.dev/skills-to-tickets) supplies the graph. [ask-matt](https://github.com/ftczz/matt-skills/blob/maintained/skills/engineering/ask-matt/SKILL.md) describes the surrounding workflow.
