# Gemini Viz App

Static visualization for the v1 (January 2026) Gemini study results. Plain Node.js HTTP server using only built-in modules — no `npm install` step.

## What's in this folder

| Path | Purpose |
|---|---|
| `server.js` | Tiny HTTP server (~40 lines) routing /, /api/bundle, /api/drift_split |
| `package.json` | Marks this as a Node app (no external deps) |
| `index.html`, `analytics.html`, `pages/stats.html` | UI pages |
| `app.js`, `styles.css` | Frontend |
| `data/master_bundle.json` | Pre-computed Gemini study data (~38 MB) |
| `data/master_data.json`, `data/index.json` | Smaller metadata bundles |
| `data/enrichment/drift_split_tables.json` | Drift analysis artifact |

## How to run (local)

Requires Node.js 18+.

```bash
git clone https://github.com/Saccarab/geo-gemini-data-viewer.git
cd geo-gemini-data-viewer
node server.js
```

Then open http://localhost:3000 in your browser.

To use a different port:

```bash
PORT=8080 node server.js
```

(On Windows PowerShell: `$env:PORT=8080; node server.js`)

## Notes

- No external dependencies — `server.js` uses only Node's built-in `http` and `fs` modules.
- The data bundle (`data/master_bundle.json`, ~38 MB) is loaded on demand from disk, so memory usage stays low.
