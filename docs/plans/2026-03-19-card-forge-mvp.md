# CardForge MVP Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a Claude Code Skill that fetches a URL, generates knowledge summary cards, and outputs a self-contained interactive HTML file for learning.

**Architecture:** Two files — an HTML template (`template.html`) with inlined CSS/JS that renders card data, and a skill instruction file (`card-forge.md`) that tells Claude how to fetch content, generate card JSON, inject it into the template, and write the output. The HTML template uses three placeholders (`{{CARD_DATA}}`, `{{TITLE}}`, `{{SOURCE}}`) that get replaced at generation time.

**Tech Stack:** HTML5, CSS3, vanilla JavaScript (no dependencies). Claude Code Skill (Markdown instruction file).

**Spec:** `docs/specs/2026-03-19-card-forge-design.md`

---

### Task 1: HTML Template — Page Shell and Layout

**Files:**
- Create: `skills/card-forge/template.html`

Build the outer HTML structure with all three placeholder slots, the top bar, card container, and bottom bar. No card logic or styling yet — just the semantic skeleton.

- [ ] **Step 1: Create the HTML template skeleton**

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>{{TITLE}} — CardForge</title>
  <style>
    /* Styles will be added in Task 2 */
  </style>
</head>
<body>
  <header class="top-bar">
    <h1 class="doc-title">{{TITLE}}</h1>
    <a class="source-link" href="{{SOURCE}}" target="_blank" rel="noopener">Source ↗</a>
  </header>

  <main class="card-container">
    <div class="card" id="card-display">
      <span class="card-category" id="card-category"></span>
      <h2 class="card-title" id="card-title"></h2>
      <p class="card-summary" id="card-summary"></p>
      <ul class="card-keypoints" id="card-keypoints"></ul>
    </div>
  </main>

  <footer class="bottom-bar">
    <button class="nav-btn" id="prev-btn" aria-label="Previous card">← Prev</button>
    <span class="progress" id="progress">1 / 1</span>
    <button class="nav-btn" id="next-btn" aria-label="Next card">Next →</button>
  </footer>

  <div class="shortcut-hint">← → arrow keys to navigate</div>

  <script>
    const DATA = {{CARD_DATA}};
    // JS will be added in Task 3
  </script>
</body>
</html>
```

- [ ] **Step 2: Verify the skeleton renders in browser**

Open the file directly in a browser (placeholders won't work yet, but the structure should be visible). Manually replace `{{CARD_DATA}}` with a sample JSON object and `{{TITLE}}`/`{{SOURCE}}` with test values to confirm the page loads without errors.

Sample test data for manual verification:
```json
{"meta":{"title":"Test Doc","source":"https://example.com","generatedAt":"2026-03-19","lang":"auto"},"cards":[{"id":1,"title":"Overview","summary":"This is a test card.","keyPoints":["Point 1","Point 2"],"category":"Basics"}]}
```

- [ ] **Step 3: Commit**

```bash
git add skills/card-forge/template.html
git commit -m "feat: add HTML template skeleton with placeholders"
```

---

### Task 2: HTML Template — CSS Styling

**Files:**
- Modify: `skills/card-forge/template.html` (the `<style>` block)

Add all CSS: light theme, responsive layout, card styling, top/bottom bar, navigation buttons, progress indicator. The card container should take ~70% viewport height and center the card vertically and horizontally.

- [ ] **Step 1: Add the complete CSS**

Replace the `/* Styles will be added in Task 2 */` comment in the `<style>` block with:

```css
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;
  background: #f5f5f7;
  color: #1d1d1f;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

.top-bar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 16px 24px;
  background: #fff;
  border-bottom: 1px solid #e5e5e7;
  flex-shrink: 0;
}

.doc-title {
  font-size: 18px;
  font-weight: 600;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
  max-width: 70%;
}

.source-link {
  font-size: 14px;
  color: #0071e3;
  text-decoration: none;
  flex-shrink: 0;
}

.source-link:hover {
  text-decoration: underline;
}

.card-container {
  flex: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 24px;
  overflow: hidden;
}

.card {
  background: #fff;
  border-radius: 16px;
  padding: 40px;
  max-width: 640px;
  width: 100%;
  box-shadow: 0 2px 12px rgba(0, 0, 0, 0.08);
  transition: transform 0.3s ease, opacity 0.3s ease;
}

.card.slide-left {
  transform: translateX(-60px);
  opacity: 0;
}

.card.slide-right {
  transform: translateX(60px);
  opacity: 0;
}

.card-category {
  display: inline-block;
  font-size: 12px;
  font-weight: 600;
  color: #6e6e73;
  background: #f0f0f2;
  padding: 4px 12px;
  border-radius: 100px;
  margin-bottom: 16px;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.card-category:empty {
  display: none;
}

.card-title {
  font-size: 24px;
  font-weight: 700;
  line-height: 1.3;
  margin-bottom: 16px;
}

.card-summary {
  font-size: 16px;
  line-height: 1.6;
  color: #424245;
  margin-bottom: 20px;
}

.card-keypoints {
  list-style: none;
  padding: 0;
}

.card-keypoints li {
  font-size: 15px;
  line-height: 1.5;
  color: #515154;
  padding: 8px 0 8px 24px;
  position: relative;
  border-top: 1px solid #f0f0f2;
}

.card-keypoints li:last-child {
  border-bottom: 1px solid #f0f0f2;
}

.card-keypoints li::before {
  content: "•";
  position: absolute;
  left: 8px;
  color: #0071e3;
  font-weight: bold;
}

.bottom-bar {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 24px;
  padding: 16px 24px;
  background: #fff;
  border-top: 1px solid #e5e5e7;
  flex-shrink: 0;
}

.nav-btn {
  background: none;
  border: 1px solid #d2d2d7;
  border-radius: 8px;
  padding: 8px 20px;
  font-size: 14px;
  color: #1d1d1f;
  cursor: pointer;
  transition: background 0.15s;
}

.nav-btn:hover {
  background: #f0f0f2;
}

.nav-btn:disabled {
  opacity: 0.3;
  cursor: default;
}

.nav-btn:disabled:hover {
  background: none;
}

.progress {
  font-size: 14px;
  color: #6e6e73;
  min-width: 60px;
  text-align: center;
}

.shortcut-hint {
  text-align: center;
  font-size: 12px;
  color: #aeaeb2;
  padding: 8px;
  flex-shrink: 0;
}

/* Responsive: mobile */
@media (max-width: 600px) {
  .card {
    padding: 24px;
    border-radius: 12px;
  }

  .card-title {
    font-size: 20px;
  }

  .card-summary {
    font-size: 15px;
  }

  .top-bar {
    padding: 12px 16px;
  }

  .doc-title {
    font-size: 16px;
  }

  .card-container {
    padding: 16px;
  }
}
```

- [ ] **Step 2: Verify styling in browser**

Open `template.html` in a browser with the same manually injected test data from Task 1. Verify:
- Top bar shows title and source link
- Card is centered with white background, rounded corners, shadow
- Bottom bar shows prev/next buttons and progress
- Resize window to mobile width (< 600px), verify responsive layout
- No scrollbar on the card container (card fits within viewport)

- [ ] **Step 3: Commit**

```bash
git add skills/card-forge/template.html
git commit -m "feat: add CSS styling — light theme, responsive layout, card design"
```

---

### Task 3: HTML Template — JavaScript Navigation Logic

**Files:**
- Modify: `skills/card-forge/template.html` (the `<script>` block)

Add all JavaScript: card rendering, keyboard navigation (left/right arrows), button click navigation, mobile swipe (50px threshold), progress indicator, slide transition animation.

- [ ] **Step 1: Add the complete JavaScript**

Replace the `// JS will be added in Task 3` comment in the `<script>` block with:

```javascript
const cards = DATA.cards;
let currentIndex = 0;

const cardEl = document.getElementById('card-display');
const categoryEl = document.getElementById('card-category');
const titleEl = document.getElementById('card-title');
const summaryEl = document.getElementById('card-summary');
const keypointsEl = document.getElementById('card-keypoints');
const progressEl = document.getElementById('progress');
const prevBtn = document.getElementById('prev-btn');
const nextBtn = document.getElementById('next-btn');

function renderCard(index) {
  const card = cards[index];
  categoryEl.textContent = card.category || '';
  titleEl.textContent = card.title;
  summaryEl.textContent = card.summary;
  keypointsEl.innerHTML = card.keyPoints
    .map(p => `<li>${p}</li>`)
    .join('');
  progressEl.textContent = `${index + 1} / ${cards.length}`;
  prevBtn.disabled = index === 0;
  nextBtn.disabled = index === cards.length - 1;
}

function goTo(newIndex, direction) {
  if (newIndex < 0 || newIndex >= cards.length) return;
  const slideOut = direction === 'next' ? 'slide-left' : 'slide-right';
  const slideIn = direction === 'next' ? 'slide-right' : 'slide-left';

  cardEl.classList.add(slideOut);
  setTimeout(() => {
    currentIndex = newIndex;
    renderCard(currentIndex);
    cardEl.classList.remove(slideOut);
    cardEl.classList.add(slideIn);
    requestAnimationFrame(() => {
      requestAnimationFrame(() => {
        cardEl.classList.remove(slideIn);
      });
    });
  }, 300);
}

prevBtn.addEventListener('click', () => goTo(currentIndex - 1, 'prev'));
nextBtn.addEventListener('click', () => goTo(currentIndex + 1, 'next'));

document.addEventListener('keydown', (e) => {
  if (e.key === 'ArrowLeft') goTo(currentIndex - 1, 'prev');
  if (e.key === 'ArrowRight') goTo(currentIndex + 1, 'next');
});

// Mobile swipe support
let touchStartX = 0;
let touchStartY = 0;

document.addEventListener('touchstart', (e) => {
  touchStartX = e.changedTouches[0].clientX;
  touchStartY = e.changedTouches[0].clientY;
}, { passive: true });

document.addEventListener('touchend', (e) => {
  const dx = e.changedTouches[0].clientX - touchStartX;
  const dy = e.changedTouches[0].clientY - touchStartY;
  // Only trigger if horizontal swipe > 50px and more horizontal than vertical
  if (Math.abs(dx) > 50 && Math.abs(dx) > Math.abs(dy)) {
    if (dx < 0) goTo(currentIndex + 1, 'next');
    if (dx > 0) goTo(currentIndex - 1, 'prev');
  }
}, { passive: true });

// Initial render
renderCard(0);
```

- [ ] **Step 2: Create a test HTML file and verify full interactivity**

Create a temporary test file `cards/test-navigation.html` by copying `template.html` and replacing the three placeholders with actual values:
- `{{TITLE}}` → `"Test Document"`
- `{{SOURCE}}` → `"https://example.com"`
- `{{CARD_DATA}}` → a JSON object with 5 test cards (varied categories, different keyPoints counts)

Test data:
```json
{
  "meta": {
    "title": "Test Document",
    "source": "https://example.com",
    "generatedAt": "2026-03-19",
    "lang": "auto"
  },
  "cards": [
    {
      "id": 1,
      "title": "Big Picture Overview",
      "summary": "This document covers the fundamentals of testing. It introduces core concepts and walks through practical examples.",
      "keyPoints": ["Core concepts explained", "Practical examples included", "Beginner-friendly approach"],
      "category": "Overview"
    },
    {
      "id": 2,
      "title": "What is Unit Testing",
      "summary": "Unit testing verifies individual components in isolation. Each test targets a single function or method.",
      "keyPoints": ["Tests run in isolation", "One function per test"],
      "category": "Core Concepts"
    },
    {
      "id": 3,
      "title": "Writing Your First Test",
      "summary": "Start by identifying the expected output for a given input. Then write an assertion that checks this expectation.",
      "keyPoints": ["Define expected output", "Write assertion", "Run and verify"],
      "category": "Getting Started"
    },
    {
      "id": 4,
      "title": "Test-Driven Development",
      "summary": "TDD flips the process: write the test first, then implement the code to make it pass. This ensures every line of code has a purpose.",
      "keyPoints": ["Write test first", "Implement to pass", "Refactor safely"],
      "category": "Methodology"
    },
    {
      "id": 5,
      "title": "Common Pitfalls",
      "summary": "Avoid testing implementation details. Focus on behavior. Flaky tests erode confidence and should be fixed immediately.",
      "keyPoints": ["Test behavior, not implementation", "Fix flaky tests immediately"],
      "category": "Best Practices"
    }
  ]
}
```

Open in browser and verify:
- First card renders with "Big Picture Overview", category "Overview", progress "1 / 5"
- Prev button disabled on first card
- Click "Next →" — card slides left, next card slides in from right
- Press right arrow key — navigates forward
- Press left arrow key — navigates back
- On last card (5/5), Next button disabled
- Progress indicator updates correctly at each step

- [ ] **Step 3: Delete the test file**

```bash
rm cards/test-navigation.html
```

- [ ] **Step 4: Commit**

```bash
git add skills/card-forge/template.html
git commit -m "feat: add JavaScript navigation — keyboard, click, swipe, slide animation"
```

---

### Task 4: Skill Instruction File

**Files:**
- Create: `skills/card-forge/card-forge.md`

Write the Claude Code Skill Markdown file that defines the skill name, description, trigger, and the full prompt instructions for card generation.

- [ ] **Step 1: Write the skill instruction file**

```markdown
---
name: card-forge
description: Fetch a web document and generate interactive HTML learning cards for first-time learners
---

You are CardForge — a skill that converts web documents into self-contained, interactive HTML learning cards.

## Invocation

The user provides a URL and optionally a `--lang` flag:

```
/card-forge <url>
/card-forge <url> --lang <code>
```

`--lang` accepts ISO 639-1 codes (e.g., `zh`, `en`, `ja`, `fr`). If omitted, keep card content in the source document's language.

## Execution Steps

### Step 1: Parse Arguments

Extract the URL and optional `--lang` parameter from the user's input.

### Step 2: Fetch Content

Use the WebFetch tool to retrieve the URL:
- **prompt**: `"Extract the full main content of this page as detailed markdown, preserving all headings, code blocks, lists, and structure. Ignore navigation, ads, footers, and sidebars."`

If WebFetch fails, inform the user: "❌ Could not access the URL. Please check the link and try again."

### Step 3: Validate Content

- If the fetched content is less than 100 characters, inform the user: "❌ The page content is too short to generate meaningful learning cards."
- If the content exceeds ~30,000 characters, proceed but focus on the most important sections.

### Step 4: Generate Card JSON

Analyze the document and produce a JSON object with this exact structure:

```json
{
  "meta": {
    "title": "<document title, max 100 chars>",
    "source": "<original URL>",
    "generatedAt": "<YYYY-MM-DD>",
    "lang": "<language code or 'auto'>"
  },
  "cards": [
    {
      "id": 1,
      "title": "<knowledge point, max 80 chars>",
      "summary": "<2-3 sentence explanation, max 300 chars, beginner-friendly>",
      "keyPoints": ["<point, max 100 chars>", "...up to 3 items"],
      "category": "<optional category label, max 30 chars>"
    }
  ]
}
```

**Rules:**
- First card MUST be a "big picture overview" of the entire document
- Order cards shallow-to-deep, following the document's logical structure
- Typically generate 8-20 cards depending on content density
- Each card covers ONE knowledge point — don't cram multiple concepts
- Write summaries that a beginner can understand without prior context
- If `--lang` is specified, translate `title`, `summary`, and `keyPoints` into the target language
- If `--lang` is omitted, set `meta.lang` to `"auto"` and keep the source document's language
- If content was truncated (> 30,000 chars), note in the overview card's summary that only key sections were covered

### Step 5: Build the HTML File

1. Read the template: use the Read tool on `skills/card-forge/template.html`
2. Replace these placeholders in the template content:
   - `{{CARD_DATA}}` → the JSON object from Step 4
   - `{{TITLE}}` → the value of `meta.title`
   - `{{SOURCE}}` → the value of `meta.source`
3. Determine the output filename:
   - Slug: derive from `meta.title`, lowercase, replace spaces with hyphens, remove non-alphanumeric characters (except hyphens), collapse consecutive hyphens, strip leading/trailing hyphens, truncate to 50 chars
   - Path: `cards/YYYY-MM-DD-<slug>.html`
   - If the file already exists, append `-2`, `-3`, etc.
4. Create the `cards/` directory if it doesn't exist (use Bash: `mkdir -p cards`)
5. Write the final HTML using the Write tool

### Step 6: Report to User

Display: `"✅ Generated cards/<filename>.html — open in browser to start learning"`
```

- [ ] **Step 2: Verify skill file structure**

Read back the file and check:
- YAML frontmatter has `name` and `description`
- All 6 execution steps are present
- JSON schema matches spec exactly (no `totalCards` in meta)
- Placeholder list matches template (`{{CARD_DATA}}`, `{{TITLE}}`, `{{SOURCE}}`)
- Slug rules match spec (lowercase, hyphens, 50 char max, collision handling)
- Error messages match spec

- [ ] **Step 3: Commit**

```bash
git add skills/card-forge/card-forge.md
git commit -m "feat: add card-forge skill instruction file"
```

---

### Task 5: End-to-End Verification

**Files:**
- None created or modified — this is a manual verification task

Run the full skill flow against a real URL to verify everything works together.

- [ ] **Step 1: Run the skill on a real URL**

In Claude Code, run:
```
/card-forge https://en.wikipedia.org/wiki/Spaced_repetition
```

Verify:
- WebFetch retrieves the page content
- Claude generates card JSON (check it matches the schema)
- A file is created in `cards/` with today's date and a slug derived from the title
- The file opens in a browser and shows interactive cards

- [ ] **Step 2: Verify card content quality**

Check the generated cards:
- First card is a "big picture overview"
- Cards follow logical order (shallow to deep)
- Each card has title, summary (2-3 sentences), and 1-3 key points
- Category tags are present and meaningful
- 8-20 cards total

- [ ] **Step 3: Verify interactive features**

In the browser:
- Arrow keys navigate between cards
- Prev/Next buttons work
- Prev disabled on first card, Next disabled on last card
- Progress indicator is accurate
- Slide animation is smooth
- Responsive at mobile width (< 600px)

- [ ] **Step 4: Test with --lang flag**

Run:
```
/card-forge https://en.wikipedia.org/wiki/Spaced_repetition --lang zh
```

Verify:
- Card content (title, summary, keyPoints) is in Chinese
- `meta.lang` is `"zh"` in the JSON
- UI chrome (button labels, etc.) unchanged

- [ ] **Step 5: Test error cases**

Test with an invalid URL:
```
/card-forge https://this-does-not-exist-12345.com
```
Verify error message is shown.

- [ ] **Step 6: Commit the generated test cards (optional)**

If keeping generated cards for reference:
```bash
git add cards/
git commit -m "test: add sample generated cards for verification"
```

Or remove them:
```bash
rm -rf cards/*.html
```
