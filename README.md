# CompTIA Study Deck

A self-contained, offline-capable web app for studying **CompTIA A+, Security+, and SecAI+** — flashcards, multiple choice, term matching, and scenario-based questions, all in a single HTML file with zero backend.

**Live demo:** _add your GitHub Pages link here once deployed (see below)_

## Features

- **180+ original questions** across A+ (Core 1 & Core 2 — 220-1201/1202), Security+ (SY0-701), and SecAI+ (CY0-001), mapped to all 15 official exam domains and weighted to match each exam's published domain percentages.
- **Four study modes:** flashcards, multiple choice, term matching, and scenario/PBQ-style judgment questions.
- **Spaced repetition:** a simplified SM-2 scheduling algorithm reschedules flashcard review intervals based on self-rated recall (Again / Hard / Good / Easy).
- **Type-to-answer flashcards:** optionally type your answer before flipping — a fuzzy word-overlap matcher checks it against the stored answer and colors the card, without requiring an exact string match.
- **Domain filtering** per certification, so you can drill a single exam objective at a time.
- **Import / export:** add questions through an in-app form, bulk-import via JSON or CSV, or export your current question bank as a backup.
- **Zero backend:** all progress and custom content persist in the browser's local storage. No account, install, server, or internet connection required after the page loads.

## Tech stack

Vanilla HTML, CSS, and JavaScript. No build step, no framework, no dependencies.

## Getting started

Clone the repo and open `index.html` in any modern browser:

```bash
git clone https://github.com/<your-username>/comptia-study-deck.git
cd comptia-study-deck
open index.html   # macOS — or just double-click the file
```

No install step, no `npm install` — it's a static file.

## Deploying with GitHub Pages

This is a static site, so Pages works out of the box:

1. Push this repo to GitHub.
2. Go to **Settings → Pages**.
3. Under "Build and deployment," set **Source** to "Deploy from a branch," branch `main`, folder `/ (root)`.
4. Save. Your live demo will be at `https://<your-username>.github.io/<repo-name>/`.

## Extending the question bank

Two ways to add content:

- **In-app:** use the "Add / Import Questions" panel to add a single question, or paste a JSON array of questions.
- **CSV:** download the in-app CSV template and bulk-import flashcards/MCQs.

JSON schema for import:

```json
{
  "type": "flashcard | mcq | scenario | matching",
  "domain": "string — must match an existing domain for that certification",
  "front": "string (flashcard only)",
  "back": "string (flashcard only)",
  "q": "string (mcq/scenario only)",
  "options": ["string", "string", "string", "string"],
  "answer": 0,
  "explanation": "string (optional)",
  "scenario": "string (scenario only)",
  "pairs": [{ "term": "string", "def": "string" }]
}
```

## Sharing outside of Git

If you need to hand this to someone who isn't cloning the repo (e.g., a non-technical tester over email), see [`TESTING.md`](TESTING.md) — email and cloud-drive preview panes block the JavaScript that renders the app, so there's a specific, correct way to open it.

## Project background

Built as a self-directed study tool while preparing for the CompTIA A+, Security+, and SecAI+ certifications — covers all three exams' current objective domains with content authored against the official exam blueprints, plus a working spaced-repetition scheduler and fuzzy-match answer checker.

## License

MIT — see [LICENSE](LICENSE).
