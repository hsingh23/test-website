# test-website — Stamps Backpackers Hostel & Tours (Chiang Mai)

A single-page static marketing website for **Stamps Backpackers Hostel & Tours**,
a social backpackers hostel in Chiang Mai, Thailand. It presents the hostel's
story, services, testimonials, and a contact section with an embedded Google Map,
and is intended to be served as-is by any static file server or static host.

The repo began life as `# test-website` (a GitHub web-UI placeholder README);
the full documentation set was added on 2026-09-08.

## Stack

- **Plain HTML5 / CSS3 / vanilla JavaScript** — no framework, no bundler, no
  package manager, no build step.
- **Font Awesome 6** via CDN (`cdnjs.cloudflare.com`) for icons.
- **Google Maps embed** iframe in the contact section.
- **Google IDX / Firebase Studio** workspace config (`.idx/dev.nix`,
  `.vscode/settings.json`) — development-environment only, irrelevant at runtime.

## Quickstart

No installation is required.

```bash
# from the repo root, serve the directory with any static server, e.g.:
python3 -m http.server 8080
# then open http://localhost:8080
```

Opening `index.html` directly in a browser also works. There are no environment
variables, no secrets, and no server-side components.

## Structure

```
index.html          # the entire site: one page, anchor-linked sections
css/styles.css      # all styling: design tokens, layout, 3 responsive breakpoints
js/script.js        # nav toggle, sticky navbar, smooth scroll, form stub, footer year
.idx/dev.nix        # IDX/Firebase Studio workspace definition (dev only)
.vscode/            # editor settings for IDX (dev only)
```

Page sections (anchors): `#hero`, `#about`, `#culture`, `#services`,
`#reviews`, `#contact`.

## Status & known gaps

- The `images/` directory referenced by `index.html` and `styles.css`
  (hero background, hostel photos, favicon) is **not committed**; assets must be
  supplied or references removed.
- The contact form has no backend — `js/script.js` intercepts submit and shows an
  alert only.
- Some copy contains leftover artifacts (stray `[3]`/`[7]` citation markers, a
  malformed `https="..."` Instagram href, placeholder phone number).

## Documentation

- [CHANGELOG.md](CHANGELOG.md) — full commit history, newest first.
- [AGENTS.md](AGENTS.md) — guidance for coding agents working in this repo.
- [architectural-diary/](architectural-diary/) — narrative history and decision records.
- [prompt.md](prompt.md) — one-shot prompt to recreate this site from scratch.
