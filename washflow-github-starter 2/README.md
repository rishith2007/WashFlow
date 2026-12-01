# WashFlow — GitHub starter

Voice-first business order management prototype for small businesses.

## Features
- Dashboard and sample laundry orders
- Add, edit, search and advance orders through workflow stages
- Browser voice commands (where Web Speech API is supported) plus text fallback
- Rule-based deadline risk indicators
- Customer reply templates in English, Hindi and Kannada
- Browser `localStorage` persistence

## Run locally
Open `index.html` in a modern browser, or run:
```bash
python3 -m http.server 8000
```
Then visit `http://localhost:8000`.

## Example commands
- `Move order 1042 to drying`
- `Show me orders due today`
- `Which orders may be delayed?`
- `Mark order 1042 as ready for delivery`

## Prototype limitations
This is a front-end prototype. Data stays in the current browser and is not shared across devices. Delay estimates use simple rules, not a trained ML model. Customer replies use templates rather than a live LLM. Voice input depends on browser support and microphone permission; if unavailable, use text commands.

## Deploy on GitHub Pages
1. Create a public GitHub repository.
2. Upload `index.html`, `styles.css`, and `app.js` (and this README).
3. Open repository **Settings → Pages**.
4. Select **Deploy from a branch**, choose `main` and `/ (root)`, then Save.
5. Wait for the published URL to appear in the Pages section.
