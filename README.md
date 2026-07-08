# QCAB Generator

A tiny, standalone web tool that turns a list of questions into a **QCAB** — a
*Question-cum-Answer Booklet*: an index page followed by ruled, blank UPSC-Mains-style
answer pages, exported as a PDF.

You type or paste your questions, tick the ones you want, and click **Generate QCAB PDF**.
Everything runs in your browser — nothing is uploaded, there's no backend, and there are no
accounts or keys. The only external piece is [jsPDF](https://github.com/parallax/jsPDF),
loaded from a CDN.

Modelled on <https://anand-verma.github.io/projects/qcab-generator/>, but leaner: it has no
built-in question bank and no data source — the questions are your own input.

## Use it

- **Add a question**: type the question, pick **Marks** (10 / 15 / 20), optionally add
  **Year**, **Paper**, and **Q. No**, then **Add question** (or `Cmd`/`Ctrl` + `Enter`).
- **Paste many at once**: click *or paste many at once* and enter one question per line as
  `question | marks | year | paper | q.no`. Only the question is required; marks defaults to 15.
- **Pick and generate**: untick anything you don't want, watch the live counters
  (count / total marks / ×10 / ×15 / ×20), then **Generate QCAB PDF**. It saves as `QCAB.pdf`.

Each question gets `ceil(marks / 6)` answer pages (10 → 2, 15 → 3, 20 → 4).

## Run locally

It's a single file, so just open it:

```bash
open index.html          # macOS — opens in your default browser
```

Or serve it (handy if your browser is fussy about `file://`):

```bash
python3 -m http.server 4599
# then visit http://localhost:4599
```

## Deploy to GitHub Pages (free, ~5 minutes)

This is a static site, so GitHub Pages serves it as-is with no build step.

1. **Create a new repo** on GitHub named `qcab-generator` (keep it separate from any other
   project). Public is fine — there are no secrets in this code.

2. **Push this folder to it:**

   ```bash
   cd /Users/justinjose/qcab
   git init
   git add index.html README.md
   git commit -m "QCAB generator"
   git branch -M main
   git remote add origin https://github.com/<your-username>/qcab-generator.git
   git push -u origin main
   ```

3. **Turn on Pages:** in the repo, go to **Settings → Pages**. Under *Build and deployment*,
   set **Source = Deploy from a branch**, **Branch = `main`**, **Folder = `/ (root)`**, and
   **Save**.

4. Wait a minute, then your tool is live at:

   ```
   https://<your-username>.github.io/qcab-generator/
   ```

   Bookmark that URL — that's the whole app.

> Note: `CLAUDE.md` and `.claude/` are working notes for this repo and aren't needed by the
> site. You can commit them or leave them out; either way Pages only serves `index.html`.

## Optional: open it from inside Notion

If you'd rather reach the tool without leaving Notion, embed the Pages URL:

1. On any Notion page, type `/embed` and press Enter.
2. Paste `https://<your-username>.github.io/qcab-generator/` and click **Embed link**.

The tool then renders inside that Notion page and works exactly the same. This is purely for
convenience — the bookmarked URL works identically on its own.

## Files

- **`index.html`** — the entire application (UI + PDF generation, vanilla HTML/CSS/JS).
- **`README.md`** — this file.
- **`CLAUDE.md`** — project notes (design history, field mapping, archived Notion plan).
- **`.claude/launch.json`** — local preview config.
