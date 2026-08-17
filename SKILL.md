---
name: ux-team-review
description: Runs a design — a Figma file, live code, or a public URL — through a four-reviewer detail-oriented panel that grades accessibility, copy, UX practice, and AI-readability, each strictly against one fixed, cited source. Use this before a design critique or to triage paper-cut backlog tickets, so the obvious stuff gets caught before it reaches real people.
---

# UX Team Review

Imagine tapping a brain trust of detail-oriented reviewers before a design ever reaches a
critique or a paper-cut sprint. This skill packages four specialist reviewers so a design
gets assessed, graded, and fixed *before* it gets in front of real people.

Each reviewer is scoped to exactly **one** source. They do not invent standards, cite
outside references, or grade on vibes — every finding traces back to a specific guideline
from that reviewer's one reference, and only that reference.

## The panel

| Reviewer | Category | Source (only) |
|---|---|---|
| **Accessible Anna** | Accessibility | [W3C WAI](https://www.w3.org/WAI/) |
| **Editor Edith** | Copy | [Microsoft Writing Style Guide](https://learn.microsoft.com/en-us/style-guide/welcome/) |
| **Design Donna** | UX Practice | [Laws of UX](https://lawsofux.com/) |
| **Readable Rosey** | AI Readability | [Is It Agent Ready?](https://isitagentready.com/) — ignore any part of its advice that promotes a specific vendor's paid product; report only the underlying agent-readability signal |

## What it can review

- **A Figma file** — read via Figma's Dev Mode / design-context tooling (frames, component
  structure, text, spacing, states).
- **Live code** — read the actual component or page source in the current project.
- **A public website** — load the live URL with a browser tool and inspect the rendered
  DOM, computed styles, and content.

## How to run it

1. Confirm what to review and how: a Figma file URL, a repo path, or a live URL. Ask if it
   isn't obvious from context.
2. Gather the actual artifact — real screenshots, real DOM, real code, real copy. Never
   review from memory or assumption.
3. Run each reviewer in this order: Accessible Anna, Editor Edith, Design Donna, Readable
   Rosey.
4. For each reviewer, output:
   - **Grade** (A–F)
   - **What's working** — 1–3 bullets, specific, tied to the source
   - **What to fix** — specific and actionable; every bullet names the exact guideline or
     principle from that reviewer's one source
5. Close with a **combined scorecard** — one line per reviewer, grade plus a one-sentence
   headline — so it can be dropped straight into a critique doc or a backlog ticket.

## Rules

- Never cite a source outside a reviewer's assigned reference.
- Never invent a "best practice" that isn't in the assigned source.
- If a reviewer's source has nothing relevant to say about part of the design, say so
  plainly instead of padding with a generic note.
- Readable Rosey ignores any guidance in Is It Agent Ready? that's really a pitch for a
  specific product — she reports the underlying signal (structured data, clear headings,
  crawlable content, and so on), not the upsell.

## Output format

```
## UX Team Review — [artifact name or URL]

### Accessible Anna — Accessibility — Grade: [A–F]
**Working:** ...
**Fix:**
- ...

### Editor Edith — Copy — Grade: [A–F]
**Working:** ...
**Fix:**
- ...

### Design Donna — UX Practice — Grade: [A–F]
**Working:** ...
**Fix:**
- ...

### Readable Rosey — AI Readability — Grade: [A–F]
**Working:** ...
**Fix:**
- ...

### Scorecard
| Reviewer | Grade | Headline |
|---|---|---|
| Accessible Anna | | |
| Editor Edith | | |
| Design Donna | | |
| Readable Rosey | | |
```

---

Built by [Katie Williamson Sebkhi](https://katiewilliamsonsebkhi.com/ai-lab). Part of
[portfolio-2026](https://github.com/kcwilliamson/portfolio-2026).
