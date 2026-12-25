## What it does

`diagnosing-bugs` isolates a reported failure with the smallest useful observation. Direct evidence can justify an immediate focused fix. Diagnosis alone ends with findings and uncertainty.

## When to reach for it

Type `/diagnosing-bugs`, or the [agent](https://www.aihero.dev/ai-coding-dictionary/agent) can select it when a task fits.

- Reach for it when a failure spans components and the cause is unclear, a regression is intermittent, or the first fix failed.
- For a known issue with a decisive failing test, reuse that test.
- For a new, specified behavior use [tdd](https://github.com/ftczz/matt-skills/blob/maintained/docs/engineering/tdd.md).

## The feedback loop

Capture the symptom, then find a check that distinguishes likely explanations. Reduce the example while preserving the failure. Test one prediction at a time. For performance problems, measure the baseline before changing code.

A request may return success even when the expected window never opens. Inspect both the response and the real window. A test of a replacement launcher alone cannot establish what the user saw.

## Common questions

**Must I produce several hypotheses or approve each step?**

Only plausible explanations need investigation. Existing authorization covers routine checks within scope. A new environment or a product decision may require input.

**What if reproduction is impossible?**

Use available logs and code for a bounded investigation. Redact sensitive values, identify the missing observation and label unverified causes. Do not expand access just to complete a checklist.

## It's working if

- The observation matches the reported failure.
- The explanation predicts what a focused check will show.
- For a fix, the original scenario is checked again and temporary instrumentation is gone.
- The report distinguishes an observed result from a remaining assumption.

## Where it fits

Use it during implementation or on its own. [ask-matt](https://github.com/ftczz/matt-skills/blob/maintained/skills/engineering/ask-matt/SKILL.md) maps adjacent triage and review work.
