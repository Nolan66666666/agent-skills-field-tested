# Agent Skills That Survived Real Use

[简体中文](README.zh-CN.md)

A small collection of **agent skills** (playbooks an AI agent loads before doing a class of task) distilled from real, repeated failures in day-to-day agent work — not from theory. Each skill exists because the same mistake happened more than once, and each one is written as checkable behavior: what to do, what to verify, and what never to claim without evidence.

They are plain Markdown with YAML frontmatter (`name`, `description`), so they work with any agent runtime that supports skill files, and they read fine as checklists for humans too.

## Skills

| Skill | What it prevents |
|---|---|
| [artifact-acceptance-gate](skills/artifact-acceptance-gate/SKILL.md) | Shipping an app/dashboard whose core feature is a placeholder, or that the user cannot open from the device they named — and calling it done. |
| [recurring-delivery-health-gate](skills/recurring-delivery-health-gate/SKILL.md) | Composing fresh content every cycle for a scheduled feed whose delivery channel already expired; backlog dumps and duplicate sends on recovery. |
| [paired-device-troubleshooting](skills/paired-device-troubleshooting/SKILL.md) | Fixing a nearby fault instead of the user's actual symptom, and delivering software to their machine that fails on a missing runtime or wrong line endings. |
| [simulation-invariant-audit](skills/simulation-invariant-audit/SKILL.md) | Rule-bound simulations where the form enforces a rule but free text, meetings or another entry point walks around it. |
| [segmented-video-continuity](skills/segmented-video-continuity/SKILL.md) | Multi-segment AI video where faces, clothing, layout or lighting drift between segments and nobody frame-checked before splicing. |
| [multi-recipient-send-ledger](skills/multi-recipient-send-ledger/SKILL.md) | Personalized message bundles to many named recipients where someone is silently omitted, half-served or sent twice, and a total count hides all three. |

## Quick start

Copy any skill folder into your agent's skills directory, e.g.:

```bash
git clone https://github.com/<owner>/<repo>.git
cp -r <repo>/skills/artifact-acceptance-gate ~/.your-agent/skills/
```

Or paste a `SKILL.md` into your agent's instructions for a single task. No dependencies, no scripts, nothing to install.

## Design principles

- **Evidence before "done".** Every skill separates verified, unverified and blocked, and forbids collapsing them into one claim.
- **The user's entry point is a feature.** If they cannot open it, it is not delivered.
- **Fix the mechanism, not the instance.** When a defect is found on one surface, audit the sibling surfaces for the same defect.
- **No fabricated data.** Unavailable data is labeled unavailable, never filled in with plausible inventions.

## Contributing

Issues and pull requests are welcome — especially reports of a skill failing in the wild, and new skills distilled from your own repeated failures. See [CONTRIBUTING.md](CONTRIBUTING.md). Look for [`good first issue`](../../labels/good%20first%20issue) to start.

## License

[MIT](LICENSE)
