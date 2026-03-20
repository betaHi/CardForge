# CardForge

Turn any web article into interactive learning cards — right from your terminal.

![CardForge Screenshot](resources/screenshot.png)

CardForge is a **Claude Code Skill** that fetches a URL, extracts the key concepts, and generates a self-contained HTML file with beautifully designed learning cards you can browse in your browser.

## Features

- **URL → Cards** — Give it any article URL, get an interactive card deck
- **3D Carousel** — Smooth conveyor-belt navigation with two active cards and contextual side cards
- **Vertical Timeline** — Right-side progress tracker with section nodes, breathing light indicator, and click-to-jump
- **Fun Teacher Style** — Cards are written in a conversational, beginner-friendly tone
- **Multi-language** — Support for `--lang` flag to translate card content (e.g., `--lang zh` for Chinese)
- **Self-contained** — Each output is a single `.html` file, no dependencies, works offline
- **Completion Screen** — Finish all cards and get a summary with a friendly 🦖

## Usage

In Claude Code, run:

```
/card-forge https://en.wikipedia.org/wiki/Spaced_repetition
```

With language translation:

```
/card-forge https://example.com/article --lang zh
```

Output goes to `cards/YYYY-MM-DD-<slug>.html`. Open it in any browser.

## How It Works

1. **Fetch** — Retrieves the web page content via WebFetch (with curl fallback)
2. **Analyze** — Claude reads the document and extracts key concepts
3. **Generate** — Produces structured card data (title, summary, key points, category)
4. **Render** — Injects the data into an HTML template with CSS/JS baked in
5. **Output** — Writes a single self-contained HTML file

## Card Layout

- Two active cards displayed side-by-side on desktop
- Side cards visible at 1/3 width for context and continuity
- All cards equal height (auto-calculated from tallest)
- Conveyor-belt horizontal scroll with smooth transitions
- Vertical timeline on the right with per-card section markers

## File Structure

```
CardForge/
├── .claude/skills/card-forge/
│   ├── SKILL.md              # Skill instructions
│   └── template.html          # HTML template
├── cards/                     # Generated card files
├── docs/
│   ├── specs/                 # Design specs
│   └── plans/                 # Implementation plans
└── README.md
```
