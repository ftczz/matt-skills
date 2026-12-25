---
name: tdd
description: Use for explicit test-first requests or independently specified changes to permissions, billing, critical business calculations, defined input/output contracts, data compatibility or critical state transitions. Apply only to affected behavior.
metadata:
  descriptionZh: 明确要求测试先行，或权限、计费、关键业务计算、明确的输入输出契约、数据兼容或关键状态转换有可独立判定的变化时使用。仅覆盖相关行为。
---

# Test-driven development

Follow explicit user and approved ticket requirements. Risk tier, task size or a request for tests alone does not mandate TDD for an entire ticket.

Use `diagnosing-bugs` when the cause or causal chain is unclear, a minimal fix fails or the same failure recurs. A known cross-module fix needs no extra diagnosis.

## Choose the expected behavior

- Use approved acceptance criteria and agreed test boundaries directly. Verify proposed solutions, suspected causes and unconfirmed upstream capabilities against evidence before relying on them. Reuse reliable findings. Ask only about unresolved decisions or scope changes.
- Test through the caller-visible interface. Derive expectations from an independent example, contract, caller or known-good fixture. Check relevant project terms and ADRs. Use `codebase-design` for interface design questions.
- Cover meaningful boundaries such as rounding, deduplication, rejection or legacy inputs. Where a substitute could hide the defect, use a real object, captured fixture or integration path. Check mock responses, errors and side effects against an independent recording, documented types or a contract test.

See [tests.md](tests.md) and [mocking.md](mocking.md) for examples.

## Test one behavior at a time

1. **Red.** Reuse a relevant failing test. If an approved change supersedes an existing expectation, update just that expectation against the requirement, preserve other assertions and run it on the old implementation. Add cases only for missing coverage. Confirm failure for the intended reason. Setup errors and unrelated failures do not count.
2. **Green.** Make the smallest change and rerun the same focused check. Revisit the independent source before revising an expectation. Leave unrelated refactoring for review.

Group related regressions at an existing checkpoint or task completion. Replay the original scenario after a reduced reproduction. Reuse equivalent results for the same revision, environment and scope. Complete required acceptance and real-system checks.

If automation cannot exercise the behavior, use the closest faithful check before and after the change. Report the gap. Never claim an unrun check passed, weaken acceptance criteria or build a new platform solely for this loop.
