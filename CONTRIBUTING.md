# Contributing

Thanks for helping make these skills better. The bar here is simple: **every rule should trace back to a real failure**. Theory-only additions get pushed back; field reports get merged fast.

## Ways to contribute

- **Field report** — you used a skill and it failed, misled the agent, or missed a case. Open an issue with the task, what the agent did, and what should have happened. This is the most valuable contribution.
- **Fix or sharpen a rule** — wording that an agent misread, a check that is impossible to perform, a missing sibling surface.
- **New skill** — distilled from a failure that bit you more than once. Open a *Skill proposal* issue first so we can agree on scope before you write it.
- **Translation** — README and skill translations are welcome.

## Good first issues

Issues labeled [`good first issue`](../../labels/good%20first%20issue) are small, self-contained, and need no prior context: typo and clarity fixes, adding an example, translating a section. Comment on the issue to claim it, then open a PR referencing it.

## Skill format

Each skill lives in `skills/<kebab-case-name>/SKILL.md`:

```markdown
---
name: your-skill-name
description: One sentence: what task it covers and the check it enforces.
license: MIT
---

# Title

## Section named after a phase of the work

- Imperative, checkable rules. Say what to do and how to verify it.
- Name the failure each rule prevents, briefly, in the same bullet.
```

Rules of thumb:

- No personal data, private paths, account names, or platform-specific automation tricks. Methodology only.
- No dependency on one vendor's proprietary tools. If a step needs a tool, describe the capability ("your browser tool"), not a product-internal name.
- Keep it short enough to load whole. If it needs a table of contents, it is probably two skills.
- Separate verified / unverified / blocked in any reporting rule. Never let a skill teach an agent to claim more than it checked.

## Pull requests

- One skill or one concern per PR.
- Describe the real failure behind the change in the PR body.
- By contributing you agree your contribution is licensed under the MIT License.
