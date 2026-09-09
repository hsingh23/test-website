# Architectural diary — test-website

Running narrative of how this repository came to look the way it does.
Companion decision records live in `decisions/`.

## 2025-05-18 — The site appears, fully formed

The repository's first substantive commit (`632ddd1`, originally `ae69fd6`,
subject "init") scaffolded the entire Stamps Backpackers Hostel & Tours website
in one step: a 248-line `index.html`, 531-line `css/styles.css`, 98-line
`js/script.js`, plus Google IDX workspace files. The shape of the code —
consistent naming, citation-marker leftovers (`[3]`, `[7]`) in the marketing
copy, IDX AI features enabled in `.vscode/settings.json` — strongly suggests an
AI-assisted scaffold inside Google IDX / Firebase Studio rather than hand-grown
iterative work.

Architecturally the commit chose the simplest possible shape: one HTML page,
one stylesheet, one script, zero dependencies beyond two CDNs (Font Awesome,
Google Maps embed). See [decision 001](decisions/001-vanilla-static-stack.md)
and [decision 002](decisions/002-single-page-anchor-navigation.md).

Two latent defects shipped inside it: the stylesheet link pointed at
`css/style.css` while the file was named `css/styles.css`, and the `images/`
directory the markup references was never committed.

## 2025-05-18 — The one-character-class fix

Three minutes later, `fe073db` ("fix css", now `cf61ab7`) corrected the
stylesheet href. A minimal diff for a minimal bug: until it landed, the page
rendered as unstyled HTML. The mismatch itself is a small but honest lesson of
single-shot scaffolding — nothing exercised the page between writing it and
committing it.

## 2025-05-18 — Placeholder README

`d18418b` (GitHub web UI, author Harsh Singh, "Create README.md") added a
one-line `# test-website` README — a placeholder to make the pushed repository
non-empty on GitHub. It served as the repo's entire documentation for over a
year.

## 2025-05-18 → 2026-09-08 — Quiescence

No commits for ~16 months. The site remained a functioning static page with
known gaps (missing images, stubbed contact form, copy artifacts).

## 2026-09-08 — Documentation pass and history rewrite

A documentation agent processed the repository:

1. Analyzed all three commits (read-only worker; three per-commit analyses).
2. Rewrote all three commit messages to conventional-commit standard via a
   **messages-only** `git filter-branch` — trees byte-identical, verified
   before force-pushing with `--force-with-lease`. Original messages: `init`,
   `fix css`, `Create README.md`. See
   [decision 003](decisions/003-messages-only-history-rewrite.md).
3. Added this documentation set: README, AGENTS.md, CHANGELOG, architectural
   diary, and `prompt.md` (one-shot recreation spec).

The site code itself is untouched by this pass; the open items remain the
missing `images/` assets, the stubbed contact form, and copy cleanup.
