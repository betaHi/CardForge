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

If WebFetch fails (403, timeout, etc.), try fallback:
1. For Wikipedia URLs: use `curl` to fetch from the REST API (`https://en.wikipedia.org/api/rest_v1/page/html/<title>`), then strip HTML tags with a Python one-liner
2. For other URLs: try `curl` with a browser-like User-Agent header
3. If all methods fail, inform the user: "❌ Could not access the URL. Please check the link and try again."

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
      "title": "<short punchy title, max 60 chars>",
      "summary": "<conversational explanation, max 250 chars>",
      "keyPoints": ["<concise takeaway, max 80 chars>", "...up to 3 items"],
      "category": "<optional category label, max 20 chars>"
    }
  ]
}
```

**Content Style — Be a Fun Teacher:**
- Write like an enthusiastic teacher explaining to a curious student, NOT like a textbook
- Use casual, conversational tone: "Think of it like...", "Here's the cool part:", "You know how..."
- Use analogies and metaphors to make abstract concepts click
- Add occasional emoji (1 per card max) to keep it lively — e.g. 🧠, 💡, 🎯
- Keep it SHORT — if you can say it in fewer words, do it. Every sentence must earn its place.
- keyPoints should be memorable takeaways, not boring bullet points — write them like things you'd text to a friend

**Content Rules:**
- First card MUST be a hook — make the reader excited about WHY this topic matters, not a dry overview
- Order cards as a learning journey: hook → foundations → "aha!" moments → practical takeaways
- Generate 10-15 cards. Fewer is better than bloated.
- ONE idea per card. If you need to say "also" or "additionally", that's a second card.
- Summary: 2 sentences MAX. If you need a third, you're cramming.
- keyPoints: 2-3 short punchy items. Think "sticky notes", not "meeting minutes".
- If `--lang` is specified, translate `title`, `summary`, and `keyPoints` into the target language
- If `--lang` is omitted, set `meta.lang` to `"auto"` and keep the source document's language
- If content was truncated (> 30,000 chars), focus on the most interesting parts, not just the first sections

### Step 5: Build the HTML File

1. Read the template: use the Read tool on `.claude/skills/card-forge/template.html`
2. Replace these placeholders in the template content:
   - `{{CARD_DATA}}` → the JSON object from Step 4
   - `{{TITLE}}` → the value of `meta.title`
   - `{{SOURCE}}` → the value of `meta.source`
3. Determine the output filename:
   - Slug: derive from `meta.title`, lowercase, replace spaces with hyphens, remove non-alphanumeric characters (except hyphens and CJK/unicode letters), collapse consecutive hyphens, strip leading/trailing hyphens, truncate to 50 chars
   - If the title is entirely CJK characters, use pinyin or a short English transliteration as the slug (e.g. "科技周刊" → "keji-zhoukan")
   - Path: `cards/YYYY-MM-DD-<slug>.html`
   - If the file already exists, append `-2`, `-3`, etc.
4. Create the `cards/` directory if it doesn't exist (use Bash: `mkdir -p cards`)
5. Write the final HTML using the Write tool

### Step 6: Report to User

Display: `"✅ Generated cards/<filename>.html — open in browser to start learning"`
