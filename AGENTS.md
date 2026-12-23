# AGENTS.md — xt-ml.github.io

> Guidance for AI agents maintaining the `xt-ml` organization portal (`https://xt-ml.github.io/`).

## Project Snapshot

Static GitHub Pages root portal for the **xt-ml** organization. There is no build pipeline (`.nojekyll` disables Jekyll); files in this repository are served directly at `https://xt-ml.github.io/`.

## Repository Layout

- `index.html` — Main organization portal page (Material Design Lite tokens, Open Graph/Twitter meta tags, Schema.org JSON-LD `@graph`, and interactive theme drawer)
- `README.md` — GitHub repository overview, flagship ShadowClaw summary, and project directory table
- `llms.txt` — Machine-readable LLM discovery index pointing to full URLs across all 18 projects
- `AGENTS.md` — This file (agent conventions and cross-file sync guardrails)
- `https://xt-ml.github.io/assets/` (served by `xt-ml/assets`, `gh-pages` branch; **do not** store files under `xt-ml.github.io/assets/` because GitHub Pages routes `/assets/*` to the `xt-ml/assets` project site):
  - `assets/icons/` (`xt-ml/assets/icons/`) — Uniformly named (`<project-slug>-icon.png`) `128×128` launcher icons for the 7 WebVM kiosks
  - `assets/screenshots/` (`xt-ml/assets/screenshots/`) — Centralized, uniformly named (`<project-slug>-screenshot.png`) screenshots across 17 projects
- `docs/` — Modular organization-level guides (`README.md`, `shadow-claw.md`, `workbenches.md`, `templates-and-hubs.md`, `discovery-and-protocols.md`)
- `sitemap.xml` — XML `<sitemapindex>` referencing `sitemap-portal.xml` and the 14 auto-generated `https://xt-ml.github.io/<project>/sitemap.xml` sitemaps
- `sitemap-portal.xml` — Portal `<urlset>` covering root portal pages, `docs/*.md`, `llms.txt`, `AGENTS.md`, `shadow-claw-single-file/`, and `<image:image>` screenshot URLs (`<lastmod>` is intentionally omitted since this repo is hand-maintained without a build pipeline)
- `robots.txt` — Crawler rules pointing to `https://xt-ml.github.io/sitemap.xml`
- `404.html`, `.nojekyll`, `google82a27a3b006d2d97.html` — Static hosting metadata

## Cross-File Sync Contract

When adding, renaming, or updating a published project or route:

1. Inspect the authoritative upstream files in the child repository (`README.md`, `pages/resources/routes.json` or `pages/routes.json`, and `llms.txt` / `dist/public/llms.txt`).
2. Keep `index.html` (including its Schema.org JSON-LD `@graph` and Open Graph tags), `README.md`, `llms.txt`, and the relevant guide in `docs/` aligned without bloating any single file—deep implementation details belong in the child repository, while `docs/` summarizes organization-level architecture and links out using full HTTPS URLs.
3. Update `sitemap-portal.xml` for any new `https://xt-ml.github.io/...` root/portal pages or docs (omitting `<lastmod>`), and keep `sitemap.xml` referencing `sitemap-portal.xml` plus child `https://xt-ml.github.io/<project>/sitemap.xml` sitemaps. **Never** add `https://kherrick.github.io/...` URLs to `sitemap.xml` or `sitemap-portal.xml` (sitemaps.org requires same-host URLs).

## HTML & Accessibility Guardrails (`index.html`)

- **Preserve Theme Customizer hooks**: Do not remove or rename IDs/classes used by the inline `<script type="module">` (`#theme-drawer`, `#theme-backdrop`, `#options`, `#close-options`, `#source`, `#source-hex`, `#light`, `#dark`, `#shape-small`, `#shape-medium`, `#shape-large`, `#reset-theme`, `#dynamic-theme`, `.preset-chip`).
- **Sequential heading hierarchy**: `<header>` contains `<h1>`; `<main>` uses `<h2>` section headings, `<h3>` category/subsection headings (`h3.category-heading`, `h3.section-subheading`), `<h4>` project card titles, `<h5>` card sub-headings, and `<h6>` `.feature-item__title` cards. Never skip heading levels (e.g. `<h2>` directly to `<h4>`).
- **Accessible code blocks & escaping**: Keep `tabindex="0"`, `role="region"`, and `aria-label` on `<pre>` code blocks; escape `&amp;`, `&lt;`, and `&gt;` inside HTML content and `<code>` spans.

## Naming & Accuracy Pitfalls

- **ShadowClaw DAW**: **15** `<shadow-claw-daw-*>` Web Components vs. **50** `scdaw_*` WebMCP tools.
- **ShadowClaw Draw**: **15** `<shadow-claw-draw-*>` Web Components vs. **36** `scdraw_*` WebMCP tools.
- **TinyDuino LightMeter**: `<shadow-claw-light-meter-control-panel>` Web Component vs. **13** `tinyduino_*` WebMCP tools.
- **ShadowClaw RTL-SDR**: **14** `<shadow-claw-rtl-sdr-*>` Web Components (plus compatibility `<shadow-claw-rtl-sdr-control-panel>`) vs. **14** `rtl_sdr_*` WebMCP tools and **5** declarative skills.
- **ShadowClaw Single File**: Avoid hardcoding volatile HTML byte sizes in descriptions (bundle size varies per ShadowClaw release).
- **Published `llms.txt` availability**: The 15 ShadowClaw-built sites with root `llms.txt` are `shadow-claw`, `xeyes`, `xcalc`, `libreoffice`, `scribus`, `gimp`, `inkscape`, `pwsh-dotnet`, `shadow-claw-daw`, `shadow-claw-draw`, `shadow-claw-light-meter`, `shadow-claw-rtl-sdr`, `shadow-claw-template`, `block-garden-knowledge-hub`, and `pwgen-knowledge-hub`. Link `shadow-claw-single-file`, `shadow-claw-agent-cli-weather`, and `news-summary` via their live URLs, `README.md`, and (where present) `/.well-known/agent-skills/index.json`.

## Upstream Child Project References

| Project                      | `AGENTS.md`                                                                  | `llms.txt` / Entry                                                           |
| :--------------------------- | :--------------------------------------------------------------------------- | :--------------------------------------------------------------------------- |
| ShadowClaw                   | <https://xt-ml.github.io/shadow-claw/AGENTS.md>                              | <https://xt-ml.github.io/shadow-claw/llms.txt>                               |
| xeyes                        | <https://xt-ml.github.io/xeyes/AGENTS.md>                                    | <https://xt-ml.github.io/xeyes/llms.txt>                                     |
| xcalc                        | <https://xt-ml.github.io/xcalc/AGENTS.md>                                    | <https://xt-ml.github.io/xcalc/llms.txt>                                     |
| LibreOffice                  | <https://xt-ml.github.io/libreoffice/AGENTS.md>                              | <https://xt-ml.github.io/libreoffice/llms.txt>                               |
| Scribus                      | <https://xt-ml.github.io/scribus/AGENTS.md>                                  | <https://xt-ml.github.io/scribus/llms.txt>                                   |
| GIMP                         | <https://xt-ml.github.io/gimp/AGENTS.md>                                     | <https://xt-ml.github.io/gimp/llms.txt>                                      |
| Inkscape                     | <https://xt-ml.github.io/inkscape/AGENTS.md>                                 | <https://xt-ml.github.io/inkscape/llms.txt>                                  |
| PowerShell & .NET            | <https://xt-ml.github.io/pwsh-dotnet/AGENTS.md>                              | <https://xt-ml.github.io/pwsh-dotnet/llms.txt>                               |
| ShadowClaw Single File       | —                                                                            | <https://xt-ml.github.io/shadow-claw-single-file/README.md>                  |
| ShadowClaw DAW               | <https://xt-ml.github.io/shadow-claw-daw/AGENTS.md>                          | <https://xt-ml.github.io/shadow-claw-daw/llms.txt>                           |
| ShadowClaw Draw              | <https://xt-ml.github.io/shadow-claw-draw/AGENTS.md>                         | <https://xt-ml.github.io/shadow-claw-draw/llms.txt>                          |
| TinyDuino LightMeter         | <https://xt-ml.github.io/shadow-claw-light-meter/AGENTS.md>                  | <https://xt-ml.github.io/shadow-claw-light-meter/llms.txt>                   |
| ShadowClaw RTL-SDR           | <https://xt-ml.github.io/shadow-claw-rtl-sdr/AGENTS.md>                      | <https://xt-ml.github.io/shadow-claw-rtl-sdr/llms.txt>                       |
| ShadowClaw Template          | <https://xt-ml.github.io/shadow-claw-template/AGENTS.md>                     | <https://xt-ml.github.io/shadow-claw-template/llms.txt>                      |
| ShadowClaw Agent CLI Weather | <https://github.com/xt-ml/shadow-claw-agent-cli-weather/blob/main/AGENTS.md> | <https://github.com/xt-ml/shadow-claw-agent-cli-weather/blob/main/README.md> |
| News Summary                 | —                                                                            | <https://github.com/kherrick/news-summary/blob/main/README.md>               |
| Block Garden Knowledge Hub   | <https://kherrick.github.io/block-garden-knowledge-hub/AGENTS.md>            | <https://kherrick.github.io/block-garden-knowledge-hub/llms.txt>             |
| pwgen Knowledge Hub          | <https://kherrick.github.io/pwgen-knowledge-hub/AGENTS.md>                   | <https://kherrick.github.io/pwgen-knowledge-hub/llms.txt>                    |
