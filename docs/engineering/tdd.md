## What it does

`tdd` checks one observable behavior at a time. A trustworthy expected result comes from an independent source. A change can span ten files and still need just one focused test.

## When to reach for it

Type `/tdd`, or the [agent](https://www.aihero.dev/ai-coding-dictionary/agent) can select it when a task fits.

- Use it for an explicit test-first request or a defined change to permissions, billing, business calculations, input or output contracts, compatibility or critical state transitions.
- Use [diagnosing-bugs](https://github.com/ftczz/matt-skills/blob/maintained/docs/engineering/diagnosing-bugs.md) when the cause is unclear.
- Use existing regression coverage for behavior-preserving work. Check device or visual outcomes in a representative environment.

## Red and green

Suppose a service must accept an omitted duration but keep rejecting zero. Update the obsolete expectation for the missing field. Run it against the old implementation and check why it fails. Preserve the zero case, make the smallest change and run both checks again. Related work can share a regression run.

## Common questions

**Do I need to approve every test boundary?**

Approved criteria already establish the behavior they describe. A product conflict may still need your decision. A proposed dependency behavior needs evidence from the real dependency or its contract.

**Can a green test be misleading?**

Yes. A substitute may expose data the real object cannot return. Check a representative input through the caller's interface and replay the original scenario.

## It's working if

- You can point to the source of the expected result.
- The failure demonstrates the intended gap before the fix.
- The same check passes afterward and existing guarantees still hold.
- The report identifies anything that could only be simulated.

## Where it fits

Use this for a behavior within a larger change. [ask-matt](https://github.com/ftczz/matt-skills/blob/maintained/skills/engineering/ask-matt/SKILL.md) maps the surrounding planning, implementation and review options.
