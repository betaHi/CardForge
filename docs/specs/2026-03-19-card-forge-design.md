# CardForge MVP Design Spec

## Overview

CardForge is a Claude Code Skill that fetches web documents by URL and generates self-contained, interactive HTML learning cards. The target user is someone encountering a topic for the first time who wants to quickly build a knowledge framework — not memorize details.

## User Interface

### Invocation

```
/card-forge <url>              # Keep original document language
/card-forge <url> --lang zh    # Translate card content to Chinese
/card-forge <url> --lang en    # Translate card content to English
```

### Output

- File path: `cards/YYYY-MM-DD-<url-slug>.html`
- On completion, prompt user: `"✅ Generated cards/xxx.html — open in browser to start learning"`

## Architecture

Three layers, executed sequentially:

```
User Input                  Skill Processing                        Output
──────────                  ────────────────                        ──────
/card-forge <url>    →    1. WebFetch: fetch URL as Markdown        →   cards/<date>-<title>.html
  [--lang zh]              2. Claude: analyze doc, produce card JSON
                           3. Inject JSON into HTML template, write file
                           4. Prompt user to open file
```

### 1. Content Fetching Layer

- Use WebFetch to retrieve the URL content as Markdown
- No local file or raw text input in MVP

### 2. Card Generation Layer

- Claude analyzes the document and produces structured card data as JSON
- Cards are ordered by document logical structure, shallow to deep
- First card is always a "big picture overview"
- Card count is determined automatically by content density (typically 8-20)

### 3. HTML Rendering Layer

- A self-contained HTML template with inlined CSS and JS
- Card JSON is injected at a `{{CARD_DATA}}` placeholder
- Meta info (title, source URL) injected via `{{TITLE}}`, `{{SOURCE}}`, etc.
- Zero external dependencies

## Card Data Structure

```json
{
  "meta": {
    "title": "Document title",
    "source": "https://original-url",
    "generatedAt": "2026-03-19",
    "lang": "zh",
    "totalCards": 12
  },
  "cards": [
    {
      "id": 1,
      "title": "Card title (one knowledge point)",
      "summary": "2-3 sentence explanation in beginner-friendly language",
      "keyPoints": ["Point 1", "Point 2", "Point 3"],
      "category": "Optional category label, e.g. 'Core Concepts'"
    }
  ]
}
```

### Card Content Rules

- **title**: One sentence summarizing the knowledge point
- **summary**: 2-3 sentences, understandable by a beginner
- **keyPoints**: Up to 3 bullet points for quick review
- **category**: Optional, helps user understand which module the point belongs to

### Card Ordering Strategy

1. First card: global overview to establish overall understanding
2. Subsequent cards: ordered shallow-to-deep following document structure
3. Count determined by content density, typically 8-20 cards

## HTML Interactive Experience

### Navigation

- Left/right arrow keys or click buttons to switch cards
- Bottom progress indicator showing `3 / 12`
- Swipe left/right on mobile

### Card Display

- Each card centered, large title + body text + key points list
- Smooth slide transition animation between cards
- Category tag displayed at top of card

### Page Layout

- Top bar: document title + source link
- Center: card body area (~70% viewport height)
- Bottom bar: navigation buttons + progress indicator + keyboard shortcut hints

### Styling

- Light theme, clean and minimal
- Responsive design for both mobile and desktop
- All CSS and JS inlined, no external dependencies

## File Structure

```
CardForge/
├── skills/
│   └── card-forge/
│       ├── card-forge.md          # Skill entry point (instructions + prompt)
│       └── template.html          # HTML template with CSS/JS, card data placeholder
├── cards/                         # Generated card files
└── docs/
    └── specs/                     # Design documents
```

## Execution Flow

1. **Parse arguments** — extract URL and optional `--lang` parameter from user input
2. **Fetch content** — WebFetch retrieves the URL, returns Markdown
3. **Generate card data** — Claude follows skill prompt to analyze document, outputs JSON card data
4. **Inject into template** — Read `template.html`, replace `{{CARD_DATA}}` and meta placeholders
5. **Write file** — Output to `cards/YYYY-MM-DD-<slug>.html`
6. **Prompt user** — Display file path, suggest opening in browser

## Error Handling

- URL inaccessible → inform user to check the link
- Content too short (< 100 chars) → inform user content is insufficient for card generation
- `cards/` directory missing → create automatically

## Out of Scope (MVP)

- Dark mode
- localStorage progress persistence
- Anki export format
- Q&A / Cloze card types
- Multi-deck management
- Local file or raw text input
