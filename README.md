<div align="center">

<img src="https://raw.githubusercontent.com/storytold/pdfcraft/main/assets/app-icon/hicolor/256x256/apps/ai.storyteller.pdfcraft.png" width="96" alt="PdfCraft logo">

# pdfcraft-web

**Self-hosted, browser-only PDF editor.** Read, organize, merge, split, secure and OCR PDFs — entirely client-side.

[![Made with Rust](https://img.shields.io/badge/written%20in-Rust-8a011e?style=flat-square)](https://www.rust-lang.org)
[![WebAssembly](https://img.shields.io/badge/compiled%20to-WebAssembly-654ff0?style=flat-square)](https://webassembly.org)
[![License: MIT OR Apache-2.0](https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-b70228?style=flat-square)](./LICENSE-MIT)
[![Upstream](https://img.shields.io/badge/upstream-storytold%2Fpdfcraft-1f6feb?style=flat-square)](https://github.com/storytold/pdfcraft)
[![Version](https://img.shields.io/badge/version-0.22.0-6c757d?style=flat-square)](https://github.com/storytold/pdfcraft/releases/tag/v0.22.0)
[![Live demo](https://img.shields.io/badge/live-GitHub%20Pages-2ea44f?style=flat-square)](https://node011.github.io/pdfcraft-web/)

</div>

---

## ✨ What it does

PdfCraft is a PDF workbench written in Rust from the ground up and compiled to WebAssembly — the whole app runs in a browser tab.

- 📖 **Read** — faithful rendering: world scripts, vertical Japanese, color emoji, transparency
- 🔍 **Find & copy** — search as you type, text selection in real reading order
- 🗂️ **Organize** — rotate, delete, insert and reorder pages, with deep undo
- 🔗 **Combine, extract, split** — links, form fields, layers and bookmarks stay intact
- 🔐 **Secure** — opens RC4 → AES-256 encryption, honors author permissions
- 📝 **OCR** — built-in text recognition (scan → searchable text), runs in Web Workers
- 🕶️ **Private** — no account, no telemetry, no cloud. **Files never leave your machine**

## 🚀 Usage

### Online (GitHub Pages)

Open **[node011.github.io/pdfcraft-web](https://node011.github.io/pdfcraft-web/)** — that's it. Works on any modern browser (Chrome/Edge 91+, Firefox 89+, Safari 16.4+).

### Run locally

```bash
git clone https://github.com/node011/pdfcraft-web.git
cd pdfcraft-web
python3 -m http.server 8765
```

Then open <http://localhost:8765/>. No build step, no dependencies — it's a static site.

> **Tip:** to open a PDF on startup, add `?file=<URL-encoded document URL>` (same origin or CORS-enabled).

### Renderer flags

| URL flag | Effect |
|---|---|
| *(none)* | WebGPU if available, falls back to WebGL2 |
| `?webgl` | Force WebGL2 backend |
| `?cpu` | Force CPU rendering (slowest, most compatible) |

## 📦 What's in this repo

The official **v0.22.0 web build** of [storytold/pdfcraft](https://github.com/storytold/pdfcraft), uploaded unmodified:

| File | Purpose |
|---|---|
| `index.html` | The page; loads everything through relative URLs |
| `pdfcraft-web-*.js` / `_bg.wasm` | The app — wasm-bindgen glue + the Rust app compiled to WASM (~66 MB) |
| `pdfcraft-ocr-worker-*.js` / `_bg.wasm` | OCR engine, runs in Web Workers when you use Recognize Text |
| `models/` | ONNX text-detection/recognition models (~12 MB, CC-BY-SA-4.0) |
| `HOSTING.md` | Full hosting guide from upstream — MIME types, caching, headers, embedding |

## 🔄 Updating to a new version

1. Grab `pdfcraft-web-<version>.zip` from the [upstream releases](https://github.com/storytold/pdfcraft/releases)
2. Unzip and replace the files in this repo (except this README)
3. Commit and push — GitHub Pages redeploys automatically

## ⚖️ License & attribution

The PdfCraft source is [MIT OR Apache-2.0](./LICENSE-MIT) © the [storytold](https://github.com/storytold) authors. The ArtCraft name and logo are trademarks of the ArtCraft Team and may be used only unmodified, as part of PdfCraft. This repo redistributes the **unmodified** official web build. See [`ATTRIBUTION.md`](./ATTRIBUTION.md), [`NOTICE`](./NOTICE) and [`licenses/`](./licenses/) for third-party licenses.
