# CardForge MVP Design Spec

## Overview

CardForge is a Claude Code Skill that fetches web documents by URL and generates self-contained, interactive HTML learning cards. The target user is someone encountering a topic for the first time who wants to quickly build a knowledge framework — not memorize details.

## User Interface

### Invocation

```
/card-forge <url>              # Keep original document language (lang = "auto")
/card-forge <url> --lang zh    # Translate card content to Chinese
/card-forge <url> --lang en    # Translate card content to English
```

When `--lang` is omitted, `meta.lang` is set to `"auto"` and Claude keeps card content in the same language as the source document.

### Output

- File path: `cards/YYYY-MM-DD-<slug>.html`
- On completion, prompt user: `"✅ Generated cards/xxx.html — open in browser to start learning"`

**Slug rules:**
- Derived from the document title (not the URL path)
- Lowercased, spaces replaced with hyphens, non-alphanumeric characters (except hyphens) removed
- Truncated to 50 characters max
- If file already exists, append `-2`, `-3`, etc.

## Architecture

Three layers, executed sequentially:

```
User Input                  Skill Processing                        Output
──────────                  ────────────────                        ──────
/card-forge <url>    →    1. WebFetch: fetch URL as Markdown        →   cards/YYYY-MM-DD-<slug>.html
  [--lang zh]              2. Claude: analyze doc, produce card JSON
                           3. Inject JSON into HTML template, write file
                           4. Prompt user to open file
```

### 1. Content Fetching Layer

- Use WebFetch to retrieve the URL content as Markdown
- WebFetch prompt: `"Extract the full main content of this page as detailed markdown, preserving all headings, code blocks, lists, and structure. Ignore navigation, ads, footers, and sidebars."`
- No local file or raw text input in MVP

### 2. Card Generation Layer

- Claude analyzes the document and produces structured card data as JSON
- Cards are ordered by document logical structure, shallow to deep
- First card is always a "big picture overview"
- Card count is determined automatically by content density (typically 8-20)
- If content exceeds ~30,000 characters, Claude should focus on the most important sections and note in the overview card that the document was partially covered

### 3. HTML Rendering Layer

- A self-contained HTML template with inlined CSS and JS
- Template placeholders (exhaustive list):
  - `{{CARD_DATA}}` — the full JSON object (meta + cards)
  - `{{TITLE}}` — document title for the HTML `<title>` tag
  - `{{SOURCE}}` — original URL for the source link
- Claude reads `template.html` with the Read tool, performs string replacement on all placeholders, and writes the result with the Write tool
- Zero external dependencies

## Skill Prompt Specification

The `card-forge.md` skill file instructs Claude to:

1. **Parse the user's input** — extract the URL and optional `--lang` parameter
2. **Fetch the URL** — use WebFetch with the specified prompt
3. **Analyze the content** — identify the document's logical structure, key concepts, and knowledge points
4. **Generate JSON** — produce card data strictly matching the schema below; if `--lang` is specified, translate all card content (title, summary, keyPoints) into the target language
5. **Build the HTML** — read `template.html`, replace all placeholders, write the output file
6. **Report to user** — display the output path

The prompt must enforce:
- JSON output matches the schema exactly (validated by field constraints below)
- Card ordering follows the document's logical flow
- Language handling respects the `--lang` flag or defaults to source language
- First card is always a big-picture overview

## Card Data Structure

```json
{
  "meta": {
    "title": "Document title",
    "source": "https://original-url",
    "generatedAt": "2026-03-19",
    "lang": "auto"
  },
  "cards": [
    {
      "id": 1,
      "title": "Card title (one knowledge point)",
      "summary": "2-3 sentence explanation in beginner-friendly language",
      "keyPoints": ["Point 1", "Point 2", "Point 3"],
      "category": "Core Concepts"
    }
  ]
}
```

### Field Constraints

| Field | Type | Required | Constraints |
|-------|------|----------|-------------|
| `meta.title` | string | yes | Document title, max 100 chars |
| `meta.source` | string | yes | Original URL |
| `meta.generatedAt` | string | yes | ISO date `YYYY-MM-DD` |
| `meta.lang` | string | yes | Language code (`"auto"`, `"zh"`, `"en"`, etc.) |
| `cards[].id` | integer | yes | Sequential starting at 1 |
| `cards[].title` | string | yes | Max 80 chars |
| `cards[].summary` | string | yes | 2-3 sentences, max 300 chars |
| `cards[].keyPoints` | string[] | yes | 1-3 items, each max 100 chars |
| `cards[].category` | string | no | Max 30 chars |

Note: `totalCards` is removed from meta. The HTML template derives card count from `cards.length` directly to avoid sync issues.

### Card Ordering Strategy

1. First card: global overview to establish overall understanding
2. Subsequent cards: ordered shallow-to-deep following document structure
3. Count determined by content density, typically 8-20 cards

## HTML Interactive Experience

### Navigation

- Left/right arrow keys or click buttons to switch cards
- Bottom progress indicator showing `3 / 12` (derived from `cards.length`)
- Mobile: swipe left/right (min 50px horizontal swipe threshold; vertical scroll not intercepted)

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
2. **Fetch content** — call WebFetch with the URL and the content extraction prompt
3. **Validate content** — check content length (min 100 chars, warn if > 30,000 chars)
4. **Generate card data** — Claude follows skill prompt to analyze document, outputs JSON card data matching the schema
5. **Inject into template** — Read `skills/card-forge/template.html`, replace `{{CARD_DATA}}`, `{{TITLE}}`, `{{SOURCE}}` placeholders
6. **Write file** — create `cards/` directory if missing, output to `cards/YYYY-MM-DD-<slug>.html` (handle filename collisions)
7. **Prompt user** — display file path, suggest opening in browser

## Error Handling

- URL inaccessible → inform user to check the link
- Content too short (< 100 chars) → inform user content is insufficient for card generation
- Content very long (> 30,000 chars) → proceed but focus on key sections, note partial coverage in overview card
- `cards/` directory missing → create automatically
- Output file already exists → append numeric suffix (`-2`, `-3`, etc.)

## Out of Scope (MVP)

- Dark mode
- localStorage progress persistence
- Anki export format
- Q&A / Cloze card types
- Multi-deck management
- Local file or raw text input
- Home/End keyboard shortcuts for first/last card
