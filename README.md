# 施可 · Shi Ke

Personal homepage. Static HTML/CSS/JS, deployed on GitHub Pages.

**Live:** https://shike.github.io/ · **Company site:** https://dropleap.cn/

## Stack

- Pure HTML / CSS / Vanilla JS — zero dependencies, no build step, no webfonts
- Bilingual (zh-CN / en) — `data-en` attribute pattern + `localStorage` persistence
- Active section highlight via `IntersectionObserver`
- Accessible: skip link, focus styles, `prefers-reduced-motion`, ARIA on mobile nav.
  All text colours pass WCAG AA (≥4.5:1) on the paper background —
  `tests/test_homepage_content.py` computes the ratios and fails the suite if
  any token regresses.
- SEO: complete OG / Twitter Card / canonical / hreflang / sitemap / robots
- GEO (Generative Engine Optimization): `llms.txt`, enriched JSON-LD `@graph`
  (Person · Organization · WebSite · ProfilePage · FAQPage · 3×Book · 6×Course),
  permissive AI crawler policy

## Design system

The visual language is **「纸上讲堂」(paper & serif)**: a single warm paper
background (`#f6f3ec`), Songti Black serif display headings (system font stack,
no webfont downloads), a deep ink-blue accent (`#1f4fc2`), and hairline
dividers instead of section colour alternation. 1200px container, two
breakpoints (1024px / 768px), minimal interaction (no carousels, parallax, or
entry animations).

**This stays a personal homepage, and deliberately looks different from
[dropleap.cn](https://dropleap.cn/)** (light-blue marketing style): the company
site is the product perspective and the source of business evidence — the
delivery section points at its live cases — not a style template. Copy is
first-person; selling details (full course list, prices, signup) stay on
dropleap.cn/training.

The full system — tokens with measured ratios, information architecture,
bilingual contract, asset and brand rules — is specified in `docs/design.md`.

## Local Development

Open `index.html` directly, or serve over HTTP:

```sh
python3 -m http.server 8000
# then open http://localhost:8000
```

## Structure

```
.
├── index.html               # Page content + meta + JSON-LD (7 sections)
├── css/style.css            # Design tokens + all component styles
├── js/main.js               # i18n, nav highlight, mobile menu, QR modal
├── og-cover.jpg             # 1200x630 social preview
├── og-cover.svg             # SVG source for the preview
├── apple-touch-icon.png     # 180x180 iOS home-screen icon
├── sitemap.xml              # Search engine sitemap
├── robots.txt               # Crawler policy (incl. AI bots)
├── llms.txt                 # AI-readable summary for LLM crawlers
├── .editorconfig
├── .gitignore
├── assets/
│   ├── hero/                # Hero photograph (in-class teaching shot)
│   ├── training/            # Classroom photos (Suzhou FDE salon)
│   ├── cases/               # Client case photographs
│   ├── books/               # Book covers
│   ├── logos/               # Brand logo wall
│   └── wechat/              # Personal WeChat QR code
├── tests/                   # Contract test suite (stdlib unittest)
├── docs/design.md           # Design system & content rules (end state)
├── .lighthouserc.json       # Lighthouse CI thresholds
├── .github/workflows/
│   └── lighthouse.yml       # PR / push Lighthouse audit
└── README.md
```

## Deploy

Pushed to `main`; GitHub Pages serves automatically from the root.

## Quality Gates

`.github/workflows/lighthouse.yml` runs two jobs on push and pull request: the
contract test suite, then Lighthouse CI against the built site. Thresholds in
`.lighthouserc.json`:

- Accessibility ≥ 0.95 (error)
- SEO ≥ 0.95 (error)
- Performance / Best Practices ≥ 0.9 (warn)

Locally, run the contract suite:

```sh
python3 -m unittest discover -s tests
```

It checks five things: section/anchor structure, the bilingual contract, the
design tokens and their contrast ratios, consistency between the page and the
machine-readable layer (JSON-LD / llms.txt / sitemap), and a content red-line
list of retired claims that must never reappear.

## Notes

- To refresh the social preview: edit `og-cover.svg`, render it with headless
  Chrome, then convert to JPEG (a JPEG keeps this paper-plus-text image around
  75KB, versus several hundred KB as a PNG):
  ```sh
  "/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless \
    --disable-gpu --hide-scrollbars --force-device-scale-factor=1 \
    --screenshot=/tmp/og-cover.png --window-size=1200,630 \
    "file://$PWD/og-cover.svg"
  sips -s format jpeg -s formatOptions 92 /tmp/og-cover.png --out og-cover.jpg
  ```
- To add a new translatable string: put the Chinese in the element's text and add
  `data-en` with the English. Images take `data-en-alt`, ARIA labels take
  `data-en-aria`. Language resolves as: `?lang=` URL param (persisted) →
  `localStorage` → Chinese default.
- **`data-en` must only sit on leaf elements.** `js/main.js` replaces
  `textContent`, so tagging an element that contains markup deletes its children
  permanently — the suite asserts this never happens.
- The JSON-LD `@graph` and `llms.txt` are the main GEO levers — keep them in
  sync with the visible page content when career updates land. The suite
  cross-checks book titles, URLs, course facts, case figures and the three
  `Last updated` / `dateModified` / `lastmod` dates against each other.
- Every `section[id]` needs a unique id, and each nav link must point at one, or
  the active-section highlight silently stops working.
- The stylesheet href carries a cache-busting version parameter
  (`css/style.css?v=20261129`); bump it whenever the design system changes.

## License

© 2026 Shi Ke. All rights reserved.
