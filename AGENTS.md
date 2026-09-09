# AGENTS.md — guide for coding agents in this repo

Static single-page website. No build system, no dependencies, no tests. When in
doubt, keep it that way (see decision 001).

## Commands

There is nothing to install or build. Useful invocations:

```bash
# serve locally (any static server works)
python3 -m http.server 8080          # then open http://localhost:8080

# git hygiene
git status --porcelain
git log --oneline --decorate -10
```

There are no lint/test commands and no CI. Verification is manual (open the page).

## Architecture map

```
index.html (247 lines)   single page, sections in DOM order:
  header/navbar  -> #hero -> #about -> #culture -> #services
  -> #cleanliness-cta -> #dorms-cta -> #reviews -> #contact -> footer
css/styles.css (530)     :root design tokens (--primary-color coral #FF7F50,
                          --secondary-color orange, fonts), component classes,
                          media queries at 992px / 768px / 576px
js/script.js (97)        DOMContentLoaded handler wiring:
                          - .mobile-menu-toggle -> .nav-links.active + icon swap
                          - scroll > 50px -> .navbar.scrolled
                          - a[href^="#"] -> smooth scroll w/ navbar offset
                          - #contactForm submit -> preventDefault + alert (stub)
                          - #currentYear -> new Date().getFullYear()
.idx/dev.nix             IDX/Firebase Studio workspace (nixpkgs stable-24.05,
                          no packages enabled) — dev-env only
```

Coupling points to know: the JS selects by class/id (`#contactForm`,
`.nav-links`, `.mobile-menu-toggle`, `#currentYear`), the CSS keys off
`.scrolled`/`.active` classes added by JS, and mobile layout depends on the
`.nav-links.active` toggle.

## Conventions

- Vanilla HTML/CSS/JS only; do not introduce bundlers, npm, or frameworks
  without a new decision record.
- CSS lives solely in `css/styles.css` (design tokens in `:root`); no inline
  `style=` attributes except the map iframe dimensions.
- JS lives solely in `js/script.js`, wrapped in one `DOMContentLoaded` listener;
  no modules, no global leakage beyond that closure.
- Commit messages: conventional commits (`feat:`, `fix:`, `docs:`, ...),
  imperative subject ≤72 chars, body explaining why. (History was rewritten on
  2026-09-08 to enforce this — see decision 003.)

## Gotchas

- **`images/` is not committed.** `index.html` and `styles.css` reference
  `images/hero-bg.jpg`, `hostel-image-1/2.jpg`, `chiang-mai-culture.jpg`,
  `clean-hostel-area.jpg`, `comfortable-dorm-beds.jpg`, `favicon.ico`. The hero
  has a dark `::before` overlay so a missing image still looks intentional, but
  about/culture/CTA sections show empty blocks. Add assets or remove references
  deliberately.
- **Icons are CDN-loaded** (Font Awesome 6.0.0-beta3 via cdnjs); offline previews
  show plain squares.
- **Copy contains artifacts**: `[3]`/`[7]` citation markers from AI-generated
  draft text, a malformed Instagram href (`https="..."`, broken quotes) in two
  places, placeholder phone numbers marked "(Example)". Clean before treating
  contact details as real.
- **`#rooms` anchor does not exist** — the dorms CTA "Explore Rooms" button
  links to it; smooth-scroll code silently ignores missing targets.
- **Contact form is a stub** — `alert()` only; wiring a backend means new
  architecture (decision needed).
- History was rewritten (messages only) on 2026-09-08; old hashes found in older
  clones/PRs will not resolve. Backup branch: `backup/pre-docs-20260908`.

## Verifying changes

1. Serve the directory and load the page — check console for JS errors.
2. Exercise: mobile-width window → hamburger opens/closes `nav-links`; scroll
   past 50px → navbar gains background; every nav anchor scrolls to its section;
   footer year is current; form submit shows alert and resets.
3. Resize through 992px / 768px / 576px breakpoints.
4. `git status --porcelain` — only intended files changed; nothing in `.idx/`
   or `.vscode/` unless the change is explicitly workspace-related.

## Pointers

- Narrative history: `architectural-diary/main.md`
- Decisions: `architectural-diary/decisions/` (001 vanilla stack, 002 single
  page + anchor nav, 003 history rewrite)
- Full changelog: `CHANGELOG.md`; recreation spec: `prompt.md`
