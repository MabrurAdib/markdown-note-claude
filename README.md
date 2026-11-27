# Claude Note (PWA)

An offline-first Markdown notes, checklists, folders, and PDF export Progressive Web App.

## Files
- `index.html` — Full Claude Note app (Markdown editor, checklists, folders, drag-and-drop, search, JSON backup, PDF print)
- `manifest.json` — PWA manifest configured for **Claude Note** with PNG icons
- `sw.js` — Service worker caching the app and `marked.min.js` for offline use
- `icon-192.png` & `icon-512.png` — PNG app icons

## Setup
1. Upload all files to a GitHub repository and enable **GitHub Pages** (`Settings` → `Pages` → `main` / `/ (root)`), or wrap the ZIP directly in Boxly.
2. Open the live `https://` URL once while online so the service worker caches `marked.min.js` for offline use, then tap **Install app** / **Add to Home screen**.
