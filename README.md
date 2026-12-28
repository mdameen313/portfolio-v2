# Orbital Portfolio — Mohammed Ameen

Interactive 3D solar-system portfolio built with Three.js r169. Scroll through the chapters or click a planet to fly there (ESC or "Launch back" returns to orbit).

## Run locally

No build step or dependencies required. Either:

- **Double-click `index.html`** (works offline — Three.js is bundled in `app.js`), or
- **Run a local server** (recommended for consistent browser behavior):

```bash
node serve.js      # or: npm start
```

Then open **http://localhost:5173**. Set `PORT` to change the port.

## Deploy to GitHub Pages

1. Create a new public/private repository on GitHub.
2. Upload all files from this folder (or `git init && git add . && git commit -m "init" && git push`).
3. Repository → **Settings** → **Pages** → Build and deployment → **Deploy from a branch** → select `main` / `/(root)` → Save.
4. Your site will be live at `https://<username>.github.io/<repo-name>/` in ~1 minute.

`.nojekyll` is included so GitHub Pages serves the files as-is. All assets are relative paths, so it works at both root and sub-path URLs.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Page markup and metadata |
| `app.js` | Compiled/bundled application (app code + Three.js r169, minified, no CDN) |
| `styles.css` | Layout, HUD, planet panels and scroll chapters |
| `favicon.svg` | Browser tab icon |
| `mdameenresume.pdf` | Downloadable résumé |
| `serve.js` | Optional zero-dependency local static server |

Google Fonts (Space Grotesk / JetBrains Mono) load from Google Fonts when online; system font fallbacks are used offline.
