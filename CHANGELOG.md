# Changelog

All notable changes to this project are documented here, newest first.

> **History note (2026-09-08):** commit messages were rewritten on 2026-09-08 via a
> messages-only `git filter-branch` (trees and file contents untouched) to bring them
> up to conventional-commit standard. Hashes changed; content did not. Original
> subjects: `init`, `fix css`, `Create README.md`.

## 2026-09-08

### docs: add README, AGENTS.md, CHANGELOG, architectural diary, and one-shot recreation prompt
- Add full project README (what/why, stack, quickstart, structure).
- Add `AGENTS.md` with commands, architecture map, conventions, and gotchas for coding agents.
- Add this CHANGELOG covering the full history.
- Add `architectural-diary/` (narrative history + architecture decision records).
- Add `prompt.md`, a one-shot prompt that recreates this site from scratch.

## 2025-05-18

### fix: correct stylesheet href from style.css to styles.css
`cf61ab7` — hisingh1 (originally `fe073db`, subject "fix css")

- Point the stylesheet link in `index.html` at `css/styles.css` (was `css/style.css`).
- Without this the page rendered unstyled: the linked filename did not match the
  file created in the initial commit.

### feat: add initial Stamps Backpackers hostel website
`632ddd1` — hisingh1 (originally `ae69fd6`, subject "init")

- Scaffold a single-page static marketing site for Stamps Backpackers Hostel &
  Tours Chiang Mai.
- `index.html` (248 lines): navbar, hero, about, culture, services grid (8 items),
  two CTA bands, testimonials, contact form + embedded Google Map, footer.
- `css/styles.css` (531 lines): CSS custom properties, responsive grid layouts,
  sticky navbar states, three breakpoints (992px / 768px / 576px).
- `js/script.js` (98 lines): mobile menu toggle, sticky-navbar scroll class, smooth
  anchor scrolling with navbar offset, stubbed contact-form handler (alert only),
  dynamic footer year.
- `.idx/dev.nix` + `.vscode/settings.json`: Google IDX (Firebase Studio) workspace
  configuration.
- Known carried-over issue: the page initially linked `css/style.css` while the file
  on disk was `css/styles.css` (fixed in the next commit); several referenced
  `images/*` assets were never committed.

### docs: add README with project title
`ba41017` — Harsh Singh (originally `d18418b`, subject "Create README.md")

- Add `README.md` containing the single heading `# test-website`.
- Placeholder created via the GitHub web UI; replaced by the full README on 2026-09-08.
