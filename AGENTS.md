# AGENTS.md

Instructions for AI coding agents (OpenCode, Claude Code, Codex, etc.) working in this repo.

## What this repo is

A personal knowledge-base site published with **GitHub Pages** from the `docs/` folder and rendered client-side by **Docsify v4** (no build step). The `docs/` folder is also an **Obsidian vault**, so notes are authored in Obsidian and committed as-is.

## Layout

- `docs/index.html` — Docsify config (sidebar, navbar, custom renderer that turns `.ppt`/`.pptx`/`.pdf` links into download links). Edit with care.
- `docs/_sidebar.md` — the site's navigation tree. Every page that should appear on the site must be listed here.
- `docs/_navbar.md` — top navbar.
- `docs/.nojekyll` — required so GitHub Pages serves files starting with `_`. Do not delete.
- `docs/.obsidian/` — Obsidian vault settings. Don't modify; `workspace.json` is gitignored.
- Topic folders: `AI Tech`, `Computer Programming`, `Data Flames`, `ECE Essentials`, `HPC`, `K12Education`, `SOHOIT`.

## Conventions

- Content is Markdown (`.md`). Folder and file names contain spaces; that's intentional.
- When adding a page, also add it to `docs/_sidebar.md` at the matching nesting level:
  - Use root-relative links starting with `/` (relative to `docs/`).
  - URL-encode spaces as `%20`, e.g. `[Git Quick Sheet](/Computer%20Programming/git%20advanced%20guide/Git%20Quick%20Sheet.md)`.
  - Indent with 2 spaces per level; plain-text bullets act as group headings.
- Use standard Markdown links, not Obsidian `[[wikilinks]]` — Docsify does not render wikilinks.
- Images/attachments live in a subfolder beside the note (e.g. `Attachments/`, `diagrams/`); reference them with relative paths like `![alt](diagrams/foo.svg)`. `.pptx`/`.pdf` embeds are rendered as download links by the custom renderer in `index.html`.

## Previewing

No build is needed. To preview locally: `npx docsify-cli serve docs` (or any static server rooted at `docs/`), then open http://localhost:3000.

## Don'ts

- Don't add a build system, framework, or package.json unless asked.
- Don't rename or move existing folders/files without updating `_sidebar.md` and any inbound links.
