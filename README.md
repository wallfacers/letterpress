# Letterpress

A Claude Code skill that produces self-contained HTML artifacts instead of markdown. Turns walls of text into spatial, interactive documents your stakeholders actually engage with.

## What It Does

When Claude would normally dump a long markdown document, Letterpress produces a single `.html` file — no build step, no dependencies, just open it in a browser. The output uses a warm, print-inspired design system with serif headings, 1.5px borders, and a cohesive clay/olive/ivory palette.

**20 built-in patterns** cover the most common agent communication tasks:

| Category | Patterns |
|----------|----------|
| Exploration & Planning | Code comparison, visual design directions, implementation plans |
| Code Review | Annotated PRs, PR writeups, module maps |
| Design | Living design systems, component variants |
| Prototyping | Animation sandboxes, clickable flows |
| Diagrams | SVG figure sheets, annotated flowcharts |
| Presentations | Arrow-key slide decks |
| Research | Feature explainers, concept explainers |
| Reports | Weekly status, incident timelines |
| Custom Editors | Ticket triage boards, feature flag editors, prompt tuners |

## Design System

Every artifact uses a consistent visual language:

- **Colors**: ivory background, slate text, clay (terracotta) accents, olive for positive signals
- **Typography**: serif headings at weight 500, system-ui body, monospace for code and labels
- **Borders**: 1.5px width (never 1px), border-based separation with minimal shadows
- **Components**: cards, code blocks, collapsible sections, tabs, timelines, chips, pills, callout boxes

The full design system specification lives in `SKILL.md`, with detailed implementation guides in `references/patterns-catalog.md`.

## Installation

### Via Claude Code Plugin Marketplace

```bash
/plugin marketplace add wallfacers/letterpress
/plugin install letterpress@letterpress
```

### Manual Installation

Clone or copy the `skills/letterpress/` folder into your local skills directory:

```bash
# Personal (available across all projects)
cp -r skills/letterpress ~/.claude/skills/letterpress

# Project-level (shared with team via git)
cp -r skills/letterpress .claude/skills/letterpress
```

## Usage

Once installed, the skill activates automatically when Claude detects an opportunity to produce HTML instead of markdown. You can also invoke it explicitly:

```
/letterpress Create a project overview for my codebase
/letterpress Compare these two API approaches side by side
/letterpress Make a weekly status report
```

### When HTML is Better Than Markdown

- **Comparing things** side-by-side (columns, split panes)
- **Showing spatial relationships** (architecture diagrams, flow charts)
- **Visual review** (color palettes, layouts, typography)
- **Interactivity** (filtering, sorting, drag-drop)
- **Long structured documents** (collapsible sections, tabs, navigation)
- **Recurring report formats** (template-enforced structure)

### When to Stick With Markdown

- Simple one-sentence answers
- Code generation (user wants source files)
- User explicitly asks for markdown
- Output feeds into another tool that expects text
- Content fits in 2-3 paragraphs

## Philosophy

**Spatial over Linear.** Architecture diagrams, comparisons, and design variants are spatial. Markdown flattens them into linear text that forces readers to mentally reconstruct relationships. HTML restores the spatial dimension.

**Self-Contained.** Every output is a single `.html` file. No build step, no `npm install`, no export pipeline. Open it directly in a browser.

**The Artifact Feeds Back.** Interactive editors end with export buttons — turning user actions back into text they can paste into the agent or commit.

## Project Structure

```
letterpress/
├── .claude-plugin/
│   └── marketplace.json          # Plugin marketplace config
├── skills/
│   └── letterpress/
│       ├── SKILL.md              # Skill instructions + design system
│       └── references/
│           └── patterns-catalog.md  # 20 pattern implementation guides
├── README.md                     # This file
└── LICENSE                       # Apache 2.0
```

## License

Apache License 2.0 — see [LICENSE](LICENSE) for details.
