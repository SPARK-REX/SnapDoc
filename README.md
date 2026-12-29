# SnapDoc — Fast Document Scanner (Web & Android)

A fast, private, **offline-first** document scanner built by **[SPARK-REX (Akhin K)](https://github.com/SPARK-REX)**.

Everything runs **100% locally on your device** — no uploads, no accounts, no cloud processing.

try : https://spark-rex.github.io/SnapDoc/

## Features
- **Live Camera + Auto Edge Detection:** Real-time quadrilateral detection with median-of-5 + EMA smoothing and toggleable **Auto-Capture** (`OFF` by default).
- **Document Filters:** **Color**, **Enhanced**, and crisp **B&W** (darker text, cleaner white paper).
- **Non-Destructive Editor (OLED `#000000`):**
  - **Free Corners** & **Linked Rect** crop modes
  - **Pen**, translucent **Highlighter**, and **draggable Text** notes
  - **Rotate 90°**, **Full Page**, **Auto-Detect**, and apply filter to all pages
- **Page Management:** Multi-select **Cut / Copy / Paste / Delete**, reorder, Drafts & Recent PDFs, **Open PDF**, and **Combine PDFs**.
- **Extras:** **QR Scanner** & **Extract Text (OCR)** (Camera + Gallery).
- **PDF Export:** Rename before export, **Low / Mid / High** presets, frosted top progress banner, birthday confetti popper, and compact bottom **Open / Share / Done** dock.

## Use Instantly (No Install)
Open the live website on **iPhone, Android, or Desktop**:
`https://spark-rex.github.io/SnapDoc/` *(update with your repo name once Pages is enabled)*

> On Android, you can also grab the signed **Release APK** from the [Releases](https://github.com/SPARK-REX) tab for native OpenCV & bundled Google ML Kit speed.

## Files in this Web App
- `index.html` — Complete self-contained OLED web app (pure-JS edge detection + PDF export).
- `manifest.webmanifest` & `sw.js` — Offline PWA caching & icon metadata.
- `icon.svg` — Vector SnapDoc brand mark.

## Local Preview
```bash
npx serve .
# or
python -m http.server 8080
```
Open `http://localhost:8080` in your browser (HTTPS or `localhost` is required for live camera access).

## Author
**SPARK-REX** (Akhin K) — [github.com/SPARK-REX](https://github.com/SPARK-REX)

## License
MIT
