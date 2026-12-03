# KSM Tools

A small collection of free, no-sign-up browser utilities. Everything runs client-side — no server, no accounts, no uploads.

**Live site:** https://attool.github.io/KSM-Tools/

## Tools

| Tool | Page | What it does |
| --- | --- | --- |
| Drive Direct Link Generator | [`drive-direct-link-generator.html`](drive-direct-link-generator.html) | Converts Google Drive share links into direct download links, with optional real file names via a Google Drive API key. |
| Manna JSON Generator | [`manna-generator/`](manna-generator/) | Builds the daily Manna JSON from the Tamil Bible: date, title, book/chapter/verse, content. |

## Layout

```
.
├── index.html                     # Home page / tool directory
├── drive-direct-link-generator.html
├── manna-generator/
│   ├── index.html                 # Manna tool
│   └── bible_data.js              # Tamil Bible text (~12 MB, ~1.8 MB gzipped)
├── 404.html                       # Fallback page for GitHub Pages
├── robots.txt
├── sitemap.xml
├── .nojekyll                      # Serve files as-is (skip Jekyll)
└── README.md
```

## Run locally

No build step. Either:

- double-click `index.html`, or
- serve the folder so relative paths behave like production:

```powershell
python -m http.server 8000
# then open http://localhost:8000
```

## Deploying (GitHub Pages)

This repo is published straight from the `main` branch root:

1. Push your changes to `main`.
2. GitHub Pages rebuilds automatically (usually under a minute).
3. Visit https://attool.github.io/KSM-Tools/

First-time setup only (already done for this repo): **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `main` / `(root)`**.

### Everyday update loop

```powershell
git status                  # see what changed
git add -A                  # stage everything
git commit -m "Describe the change"
git push                    # publish
```

If Pages shows a stale page, hard-refresh (`Ctrl+Shift+R`) — browsers cache HTML aggressively.

## Adding a new tool

1. Put the tool's files in their own folder (or a single `.html` file at the root), e.g. `new-tool/index.html`.
2. Add a card for it in `index.html` (copy an existing `<a class="tool-card">` block and change the `href`, heading and description).
3. Link back home from the tool's header: `<a class="logo" href="../">…</a>`.
4. Add the URL to `sitemap.xml`.

## Notes

- `bible_data.js` is large by web standards but is only fetched on the Manna page, and GitHub Pages serves it gzipped (~1.8 MB). If load time becomes a problem, the next step would be splitting it per book and loading on demand.
- `404.html` links back with an absolute `/KSM-Tools/` path because Pages serves it from arbitrary URLs. Update that link if a custom domain is added.
- The Google Search Console verification meta tag lives in `index.html` — keep it there.
