# UX Team Review

A [Claude Code Skill](https://code.claude.com/docs/en/skills) that runs a
design — a Figma file, live code, or a public URL — through a four-reviewer panel:
accessibility, copy, UX practice, and AI-readability. Each reviewer grades strictly against
one fixed, cited source. No invented standards, no vibes-based feedback.

The idea: tap a brain trust of detail-oriented reviewers before a design reaches a critique
or a paper-cut backlog sprint, so the obvious stuff gets caught before it gets in front of
real people.

## The panel

| Reviewer | Category | Source |
|---|---|---|
| Accessible Anna | Accessibility | [W3C WAI](https://www.w3.org/WAI/) |
| Editor Edith | Copy | [Microsoft Writing Style Guide](https://learn.microsoft.com/en-us/style-guide/welcome/) |
| Design Donna | UX Practice | [Laws of UX](https://lawsofux.com/) |
| Readable Rosey | AI Readability | [Is It Agent Ready?](https://isitagentready.com/) (ignoring vendor upsells) |

## Install

Copy [`SKILL.md`](./SKILL.md) into your project's `.claude/skills/ux-team-review/` directory
(or your personal `~/.claude/skills/`), then invoke it from Claude Code:

```
/ux-team-review review the wireframes in this Figma file: <url>
/ux-team-review review the live site at <url>
/ux-team-review review the components in src/components/
```

## Why one skill, not four agents

Each reviewer is a distinct lens, but the review is one job with one output — a scorecard
you can paste straight into a critique doc. Packaging it as a single skill keeps the four
passes consistent and cheap to run, instead of coordinating four separate agents with their
own context and output format.

## License

MIT — see [LICENSE](./LICENSE).

## Author

Built by [Katie Williamson Sebkhi](https://katiewilliamsonsebkhi.com/ai-lab), part of the
toolkit documented on [portfolio-2026](https://github.com/kcwilliamson/portfolio-2026).
