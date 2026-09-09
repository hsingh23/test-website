# 001 — Vanilla static stack, no build step

- Date: 2025-05-18 (commit `632ddd1`, originally `ae69fd6`)
- Status: accepted (implicitly; revisited and kept 2026-09-08)

## Context

A marketing site for a hostel needed to exist quickly. The author worked in
Google IDX / Firebase Studio with AI assistance. Hosting expectations were
"serve files somewhere"; there was no team, no pipeline, no design system.

## Decision

Build with plain HTML5, CSS3, and vanilla JavaScript: one `index.html`, one
`css/styles.css`, one `js/script.js`. No framework, no npm, no bundler, no
transpilation. Third-party surface limited to two runtime CDNs (Font Awesome
6 for icons, a Google Maps embed iframe).

## Consequences

**Positive:** zero install/build; any static host or file server works; nothing
can rot in `node_modules`; the whole site is readable in three files; no
dependency or security-update treadmill.

**Negative:** all interactivity is hand-rolled (mobile nav, smooth scroll), so
behavioral code is coupled to exact class/id names; no tooling — no linter,
formatter, or tests exist, and verification is manual; adding anything dynamic
(a real contact form) has no established pattern to follow.

Reaffirmed 2026-09-08: the absence of a build remains an asset for a site this
size. Any move to a framework should be a new decision record, not drift.
