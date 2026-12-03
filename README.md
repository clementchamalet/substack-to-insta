# substack-to-insta

Turn a public Substack article into a set of square, Instagram-ready carousel slides.

![Cover and two content slides generated from a sample article](docs/example.jpg)

*Cover and the first two content slides generated from a sample article. Cover photo: Bernard Spragg, public domain (CC0), via Wikimedia Commons.*

## Features

- **Cover slide** built from the article's header image, title, subtitle, author and date.
- **Content slides** typeset in headless Chromium: headings, paragraphs, quotes, lists and figures,
  with inline emphasis preserved.
- **Smart pagination**: blocks are measured in the browser and paragraphs or lists that do not fit
  are split across slides instead of being cut.
- **Footnotes** kept as superscript references and collected on dedicated notes slides.
- **Slide budget**: if the article needs more slides than allowed, the text size is reduced step by
  step (down to 72 %) until it fits. The command exits with code 2 if it still does not.
- Accepts article URLs, custom-domain publications and Substack Notes that link to an article.

Slides are laid out at 1080 × 1080 and rendered at 2x, so the PNG files are 2160 × 2160.

## Requirements

- Node.js 18 or later
- Chromium for Playwright

## Install

```sh
npm install
npx playwright install chromium
npm install -g .
```

## Usage

```sh
substack-to-insta <article-url> [-o <directory>] [-m <max-slides>]
```

| Option | Default | Description |
|---|---|---|
| `-o, --output <dir>` | `./output/<article-slug>` | Output directory |
| `-m, --max-slides <n>` | `20` | Maximum number of slides, cover and notes included |

Example:

```sh
substack-to-insta https://example.substack.com/p/some-article -m 12
```

```
output/some-article/
├── 01-cover.png
├── 02-slide.png
├── …
└── 12-notes.png
```

## How it works

1. `fetch.js` resolves the URL and downloads the article through Substack's public API.
2. `parse.js` turns the article HTML into typed blocks and footnotes.
3. `measure.js` and `paginate.js` measure every block at the slide width and fill pages;
   `split.js` splits blocks that overflow.
4. `render.js` picks the largest text size that fits the slide budget and screenshots each slide.

## Licence

[MIT](LICENSE)
