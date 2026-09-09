# 002 — Single page with anchor navigation

- Date: 2025-05-18 (commit `632ddd1`, originally `ae69fd6`)
- Status: accepted

## Context

The content is a linear marketing narrative: hook (hero) → identity (about,
culture) → offerings (services, CTAs) → social proof (reviews) → conversion
(contact). There are only a handful of sections and no dynamically generated
content.

## Decision

Ship one `index.html` whose sections are anchor targets (`#hero`, `#about`,
`#culture`, `#services`, `#reviews`, `#contact`). Navigation links and all CTAs
are in-page anchors. `js/script.js` implements smooth scrolling with a
fixed-navbar offset, plus a hamburger menu under 768px that toggles
`.nav-links.active`.

## Consequences

**Positive:** no routing, no page loads, one file to reason about; the
smooth-scroll handler uniformly covers every `a[href^="#"]`, including CTA
buttons scattered through the copy; deep links (`.../index.html#contact`) work
for free.

**Negative:** every future section grows a single file (index.html is already
247 lines); the pattern invites dangling anchors — the dorms CTA links to
`#rooms`, which was never created, and the smooth-scroll code silently ignores
missing targets; navigation state (mobile menu) must be managed manually with
class toggles and icon swaps.
