# Harshit Chaurasia - portfolio

Portfolio of **Harshit Chaurasia** - AI Automation Engineer: AI agents, RAG chatbots, Python and UiPath. Hand-written vanilla HTML, CSS, and JavaScript. No build step, no framework, no dependencies.

**Live:** [harshit.saakura.dev](https://harshit.saakura.dev) (primary) - [harshitrajchaurasia.github.io](https://harshitrajchaurasia.github.io) (mirror)

**Live apps:** [harshit.saakura.dev/projects](https://harshit.saakura.dev/projects/) - [PII Shield](https://pii-shield.saakura.dev) ([code](https://github.com/harshitrajchaurasia/pii-shield)), [QuillShift](https://quillshift.saakura.dev) ([code](https://github.com/harshitrajchaurasia/My-Own-RAG-Bot)), [LeadDesk AI](https://leaddesk.saakura.dev), [SP621E LED Sync](https://harshitrajchaurasia.github.io/sp621e-led-sync/) ([code](https://github.com/harshitrajchaurasia/sp621e-led-sync)), [Change impact map](https://harshitrajchaurasia.github.io/change-impact-map/) ([code](https://github.com/harshitrajchaurasia/change-impact-map)), [Guide finder](https://harshitrajchaurasia.github.io/guide-finder/) ([code](https://github.com/harshitrajchaurasia/guide-finder)), [Overnight coding team](https://harshitrajchaurasia.github.io/overnight-coding-team/) ([code](https://github.com/harshitrajchaurasia/overnight-coding-team)), [Wi-Fi camera](https://harshitrajchaurasia.github.io/esp32-s3-cam-streaming/) ([code](https://github.com/harshitrajchaurasia/esp32-s3-cam-streaming)), [Tap a Muscle](https://harshitrajchaurasia.github.io/tap-a-muscle/) ([code](https://github.com/harshitrajchaurasia/tap-a-muscle)), [PDF tamper check](https://harshitrajchaurasia.github.io/pdf-tamper-check/) ([code](https://github.com/harshitrajchaurasia/pdf-tamper-check))

## What this is

A single-page portfolio built as a static site. Everything is plain HTML/CSS/JS that you can open and read - there is no toolchain to learn, nothing to install, and nothing to compile. Editing the source and pushing to `master` deploys it.

Highlights of the build:

- **Skills linked to projects.** Every project card lists its skills; the skills panel is built from those tags, so a skill only appears if a project used it. Pick a skill to highlight its projects, point at a project to light up its skills.
- **Seven category colours** (RPA, ML, GenAI, Cloud, Code, Enterprise, Practice) shared by the hero bar, the skills panel and the project cards.
- **Light by default, with a dark toggle** via `data-theme`, resolved before first paint.
- **Projects by area.** RPA, machine learning, GenAI and Google Cloud, each a collapsible `<details>`. A closed area lists its projects as chips with their headline number; a chip opens the area and jumps to the card, and a skill filter opens every area with a match.
- **Client-first home page.** What I can build, how we would work, one line of headline numbers, and an email link that asks for the task, how often it happens and the tools in use.
- **Case studies** ("How it works") inside the two flagship project cards, plus a live PII Shield demo.
- **Icons** come from one inline SVG sprite in `index.html`; no icon library.
- **Phone layout:** section links in the top bar, photo beside the role line, thumb-sized chips.
- **Accessibility:** AA contrast, keyboard support, and a `prefers-reduced-motion` path that turns animation off.

## Structure

```
index.html        Main portfolio (loads styles.css + script.js)
styles.css        All styling and the color-token system
script.js         All behavior, one IIFE, no modules
links/index.html  "All links" page (uses /styles.css plus a small inline block)
404.html          404 page (absolute paths, served at any depth)
github-stats.json GitHub numbers for the Contact section, refreshed nightly by .github/workflows/github-stats.yml
assets/           Cert badges and other static assets
portrait.jpg/.webp Hero photo (WebP served first via <picture>)
og-card.png       1200x630 link preview, rendered from .github/og-card.html with headless Chrome
robots.txt, sitemap.xml  Search engine hints
.github/          Nightly stats workflow (workflows/) and its script plus the pre-push check (scripts/)
```

## Run locally

```bash
# A plain HTTP server is needed so fetch() and web fonts work (file:// will not)
python -m http.server 8731
# then open http://localhost:8731/index.html
```

After editing CSS or JS, append a cache-buster (for example `index.html?v=2`) when reloading, since the dev server honors caching.

## Check before pushing

```bash
python .github/scripts/check_site.py   # no internal project names or phone number, ASCII-only copy, every project has skills
```

## Deploy

Commit to `master` and push. One push updates both targets, each in about a minute:

- **harshit.saakura.dev:** Cloudflare Workers Builds serves the repo root as static assets. Every committed file is public there, `.github/` included.
- **harshitrajchaurasia.github.io:** GitHub Pages.

The only workflow is the nightly stats refresh, which commits `github-stats.json` straight to `master`, so pull before you push. Never put `[skip ci]` in a commit message: Cloudflare skips that build and the primary domain falls behind the mirror.

History was rewritten on 2026-10-26. A clone made before then should be re-cloned (or `git fetch` then `git reset --hard origin/master`).

## License

Code is free to read and learn from. Content, copy, and imagery are personal and not licensed for reuse.
