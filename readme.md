# PenTranslate — English → Bangla PDF reader

Underline any English word, phrase or sentence in a PDF with your mouse (like a pen) and instantly see its **Bangla meaning**. Built for learning: every lookup is saved to a word list you can export.

**Live app:** https://<your-github-username>.github.io/pentranslate/

## Features

- ✏️ **Pen tool** – draw under text; partial words are expanded to whole words automatically
- 🔤 **Select tool** – highlight text normally and translate it
- 📷 **Scanned PDFs** – pages with no selectable text are read with OCR ([Tesseract.js](https://github.com/naptha/tesseract.js))
- 🇧🇩 **Bangla meanings** with alternative meanings by part of speech for single words
- 🔊 **Listen** to the English pronunciation
- 📒 **Saved words** – stored in your browser, exportable as CSV
- 🎨 Four pen colours, undo, zoom, page navigation, dark mode, drag-and-drop

## Use it

Open the live app (or `index.html` locally), then drop in a PDF. Pick the pen (`P`), drag a line under the text, release.

| Shortcut | Action |
|---|---|
| `P` / `S` | Pen / Select tool |
| `Ctrl+Z` | Undo last mark |
| `Esc` | Close the translation popup |

## Privacy

- Your PDF **never leaves your browser**.
- Only the text you underline is sent to a translation service (Google Translate's public web endpoint, with MyMemory as a fallback).
- Saved words live in your browser's `localStorage`.

## Notes & limits

- Needs an internet connection (PDF.js, Tesseract.js and translation are loaded from CDNs).
- OCR takes a few seconds per page and depends on scan quality. Wait for the "Reading scanned page" badge to disappear before drawing.
- The translation endpoint is unofficial and free; it may be rate-limited or change. For heavy or commercial use, swap in the official Cloud Translation API.

## Deploy on GitHub Pages

1. Push this folder to a GitHub repository.
2. **Settings → Pages → Build and deployment**: Source = *Deploy from a branch*, Branch = `main` / `(root)`.
3. Wait a minute; your app is live at `https://<username>.github.io/<repo>/`.

## Tech

Plain HTML/CSS/JS in a single file — [PDF.js](https://mozilla.github.io/pdf.js/) for rendering, [Tesseract.js](https://tesseract.projectnaptha.com/) for OCR. No build step.

## License

MIT — see [LICENSE](LICENSE).
