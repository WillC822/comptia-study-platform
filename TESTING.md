# Sharing & Testing Instructions

This app is a single self-contained HTML file. It needs to be **opened directly
in a browser** — it will not render correctly if someone just previews it
inline inside Gmail or Google Drive.

## Why

The questions, cert tabs, and stats are built by a script when the page
loads. Gmail's inline attachment preview and Google Drive's file preview both
block scripts from running (for security). If someone views the file that
way, they'll only see a blank shell — header, empty tabs, and the Add/Import
panel — with no actual questions. That's not a broken file, it's a broken
preview.

## How to open it correctly

**Step 1 — Get the real file onto the device (don't just preview it):**

- From Gmail: click the **download** icon on the attachment, not the eye/preview icon.
- From Google Drive: use the **Download** option in the file menu, not the in-browser preview.
- If it's a `.zip`: extract it first (most systems do this by double-clicking).

**Step 2 — Open the `.html` file with a real browser:**

- Windows: right-click the file → "Open with" → Chrome or Edge
- Mac: right-click (or Control-click) → "Open With" → Safari or Chrome
- iPhone/iPad: open the Files app, tap the file, choose Safari or Chrome
- Android: open the file from Downloads/Files, choose Chrome when prompted

**Step 3 — Confirm it worked:**

You should see three certification tabs (A+, Security+, SecAI+), a row of
study mode buttons (Flashcards, Multiple Choice, Matching, Scenario/PBQ), and
stat boxes with real numbers. If you instead see a mostly blank page with
only the "Add / Import Questions" section, you're still in a preview pane —
go back to Step 1.

Progress (scores, spaced-repetition scheduling, streak) saves automatically
in the browser once opened this way — nothing to set up.

## Cloning via Git instead

If the recipient is comfortable with Git, this whole problem disappears:

```bash
git clone https://github.com/<your-username>/comptia-study-deck.git
cd comptia-study-deck
open index.html
```

Or send them the [GitHub Pages link](README.md#deploying-with-github-pages) once deployed — opening a real URL in a browser has no preview-sandboxing issue at all.
