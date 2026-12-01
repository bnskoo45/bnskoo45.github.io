# Personal site: bnskoo45.github.io

Martin's personal academic website: a single page with his bio, research, talks, writing and CV. The readers are researchers, PIs and fellowship mentors, so clear and accurate content matters more than visual flourish.

This repo is public, and so is this file. Don't put private notes here.

## Stack

- Plain static HTML. No build step, no JavaScript, no site generator.
- GitHub Pages serves the root of `main` directly (Settings → Pages → Source: "Deploy from a branch"). `.nojekyll` turns off Jekyll processing.
- Preview by opening `index.html` in a browser.

## Layout

- `index.html`: all content. One `<section>` per heading (About, Research, Talks, Writing).
- `style.css`: all styling. Color variables are at the top: light mode first, then dark mode under `prefers-color-scheme`.
- `files/`: PDFs the page links to. Short lowercase names, hyphens instead of spaces.
- `README.md`: how to edit, attach files and publish.

## Content conventions

- List entries follow one pattern: `<li><strong><a href="...">Title</a></strong> (Where, year). Description.</li>`
- Placeholders are wrapped in `<mark>...</mark>` and show highlighted. None should remain when the site is pushed.
- Link targets are case-sensitive on GitHub Pages. Check that every local `href` matches a file in the repo.
- Every file in the repo is public, linked or not. Don't add documents that show a home address, phone number or other private details.
- HTML comments are visible in the page source. Keep them to neutral editing hints.

## Design

- Academic homepage. Serif for reading (Source Serif 4), sans-serif for the name, headings and link row (Inter).
- Accent color `#9b2c2c` (light) / `#f2a196` (dark). Change colors only through the variables at the top of `style.css`.
- Keep it minimal: ask before adding JavaScript, analytics, trackers, extra pages or heavy components.

## Working with Martin

- The writing is in his voice. Suggest edits and say why; don't rewrite the bio or descriptions wholesale unless asked.
- Never invent results, numbers, citations or affiliations. If a claim needs a source or detail you don't have, ask.
- His research at ART Lab (Department of Electrical Engineering, KAIST), a value-leakage interpretability project on Qwen3.5-9B, is cleared to describe publicly. Use only details he provides.
- Show the diff and check the page in a browser before committing. Ask before pushing.
