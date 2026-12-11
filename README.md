# SS College Admit Card Portal — GitHub Pages

Static student admit-card lookup site for S.S. College, Jehanabad.

## Publish
1. Create a GitHub repository.
2. Upload the contents of this folder so `index.html` is at the repository root.
3. In **Settings → Pages**, choose **Deploy from a branch**, branch `main`, folder `/(root)`, then Save.
4. Wait for GitHub Pages to publish the site.

## Test locally
Because the site loads `data/registration-index.json` using `fetch`, open it through a local static HTTP server (not `file://`). For example, from this directory run `python -m http.server 8000`, then visit `http://localhost:8000`. This local test command is optional and is not required by GitHub Pages.

## Files
- `index.html`, `style.css`, `script.js`: website
- `data/registration-index.json`: registration number → PDF path mapping
- `cards/`: individual one-page PDFs
- `VALIDATION_REPORT.md`: extraction and validation summary

## Privacy notice
GitHub Pages is public hosting. Anyone can access published PDF URLs and the JSON index. Searching by registration number does not protect student records. Do not publish without institutional authorization and appropriate consent. For access control, use a backend with authentication.
