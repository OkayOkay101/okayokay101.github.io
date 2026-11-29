# okayokay101.github.io

Personal portfolio website for Tanatep Promtee (`@OkayOkay101`), showcasing GitHub repositories and YouTube videos on [GitHub Pages](https://okayokay101.github.io/).

[English](README.md) | [ภาษาไทย](README_TH.md)

## Features

- **Readable Paper/Ink UI:** Light editorial theme (`#FAF9F6` / `#0F172A`) with `16px` base typography and `1.7` line height.
- **GitHub Repositories:** Live sync via the [GitHub REST API](https://api.github.com/users/OkayOkay101/repos) with an offline fallback list, category filters, and search.
- **YouTube Showcase:** Independent section for [OkayOkay101-Dev](https://www.youtube.com/@OkayOkay101-Dev) with thumbnails and an inline modal player (`youtube-nocookie.com`).
- **Navigation & Accessibility:** Bilingual TH/EN toggle, `⌘K` / `Ctrl+K` quick-search modal, responsive mobile drawer, and keyboard focus rings.

## Tech Stack

- **Frontend:** Static HTML5 and vanilla JavaScript (`index.html`)
- **Styling & Icons:** [Tailwind CSS](https://cdn.tailwindcss.com/3.4.17) (`3.4.17` CDN) and [Lucide Icons](https://unpkg.com/lucide@0.460.0/dist/umd/lucide.min.js) (`0.460.0` CDN)
- **Fonts:** `Noto Sans Thai`, `Inter`, and `JetBrains Mono` via Google Fonts
- **Hosting:** GitHub Pages

## Project Layout

| Path | Purpose |
|---|---|
| [index.html](index.html) | Single-file portfolio markup, styles, and client script |
| [somedude.jpg](somedude.jpg) | Profile avatar image |
| [favicon.ico](favicon.ico) | Legacy browser favicon |
| [favicon.svg](favicon.svg) | Vector SVG favicon |
| [LICENSE](LICENSE) | MIT License |
| [.gitattributes](.gitattributes) | Git line-ending configuration |

## Setup & Usage

No build step or package installation is required. Visit the [live portfolio](https://okayokay101.github.io/), or preview locally:

```bash
python -m http.server 8000
```

Then open [localhost:8000](http://localhost:8000/) in your browser.

## License

Licensed under the [MIT License](LICENSE).
