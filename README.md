# helloshovon.cv

Online Curriculum Vitae viewer for **Md. Minaruzzaman Shovon**, hosted at [helloshovon.cv](https://helloshovon.cv/).

## Overview

`helloshovon.cv` is a lightweight, zero-build static web page that renders the CV PDF (`https://www.shovon.bd/resume.pdf`) directly in the browser using [PDF.js](https://mozilla.github.io/pdf.js/).

## Features

- **In-browser PDF rendering** via PDF.js (`3.11.174`) with high-DPI (`devicePixelRatio`) canvas scaling
- **Responsive layout** tailored for both desktop and mobile viewports (bottom toolbar on small screens, safe-area inset support)
- **Light & dark mode** automatically following `prefers-color-scheme`
- **Reader controls**: previous/next page, direct page number input, zoom in/out, `Ctrl/Cmd + Scroll` zoom, fit-to-width, double-click zoom toggle, reload, fullscreen, and a keyboard shortcuts popover
- **Deep linking**: supports `#page=N` URL hashes to open directly on a specific page
- **Keyboard shortcuts**:
  - `ArrowLeft` / `PageUp` — Previous page
  - `ArrowRight` / `PageDown` — Next page
  - `Home` / `End` — First / last page
  - `+` / `=` — Zoom in
  - `-` — Zoom out
  - `0` — Fit to width
- **Graceful fallbacks**: skeleton loading placeholder, slow-load notice, error retry, `<noscript>` fallback, and direct link to the PDF
- **SEO ready**: canonical URL, Open Graph & Twitter/X metadata, Schema.org `ProfilePage` JSON-LD, `robots.txt`, and `sitemap.xml`

## Files

```text
.
├── index.html   # Single-file CV viewer (HTML, CSS, JS)
├── robots.txt   # Search engine crawler directives
├── sitemap.xml  # XML sitemap for helloshovon.cv
└── README.md    # Project documentation
```

## Local Preview

Because the site is purely static, you can serve it with any local HTTP server:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000` in your browser.
