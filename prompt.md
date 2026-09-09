# One-shot recreation prompt — Stamps Backpackers static website

Hand this prompt to a coding agent to recreate this repository's site from
scratch. It captures goal, stack, build order, design decisions, and data model
as of 2026-09-08.

---

Build a single-page static marketing website for "Stamps Backpackers Hostel &
Tours", a social backpackers hostel in Chiang Mai, Thailand. Vanilla HTML5,
CSS3, and JavaScript only — no frameworks, no npm, no build step, no external
files beyond two CDNs. The result must be servable by any static file server.

## Page structure (in DOM order)

1. **Fixed navbar** — logo text "Stamps Backpackers", links to About,
   Services, Reviews, Contact; a "Book Now" button styled like the primary CTA;
   a hamburger toggle visible under 768px.
2. **`#hero`** — full-width background image with a dark overlay; H1
   "Experience Adventure and Comfort at Stamps Hostel"; subline about a
   comfortable, social stay; "Book Your Stay" (primary) and "Learn More"
   (secondary) buttons.
3. **`#about`** — two-column: text (hostel as a base to explore/connect/unwind;
   social atmosphere, common areas, regular events; include one guest quote)
   beside two stacked images.
4. **`#culture`** — light background band, reversed two-column: local-staff
   guidance text (temples, night markets, street food, ethical elephant
   sanctuaries, cooking classes, trekking) with an "Explore Tours" button,
   beside one image.
5. **`#services`** — 8-item responsive icon grid: Comfortable Dorms
   (semi-private beds), Social Atmosphere, Daily Activities, Engaging Tours,
   Prime Location (near Old City), Friendly Staff, Free WiFi, Cleanliness.
   Each item: Font Awesome icon, H3, one-line description. "Get in Touch"
   button centered below.
6. **`#cleanliness-cta`** and **`#dorms-cta`** — two image+text CTA bands, the
   second visually reversed (image on the other side), pushing contact and
   rooms respectively.
7. **`#reviews`** — light band, 3 testimonial cards with attributed guest
   quotes (Israel / Thailand / Ireland).
8. **`#contact`** — two-column: a Name/Email/Message form (no backend; JS
   intercepts submit, alerts a thank-you, resets) beside contact details
   (address on Chaiyapoom Road, Chiang Mai; placeholder phone and email marked
   as examples), Instagram/Facebook icons, and an embedded Google Maps iframe
   centered on the Old City area.
9. **Footer** — 4 sections: about blurb with dynamic copyright year, quick
   links, contact info, social icons.

## Styling specification

- All CSS in one `css/styles.css`; design tokens in `:root`: coral primary
  (`#FF7F50`), orange secondary (`#FFA500`), dark `#333`, light `#f8f9fa`,
  body text `#555`, Arial/sans-serif; base line-height 1.6.
- `.container` max-width 1100px auto-centered with 20px side padding.
- Buttons: `.btn` base with `.btn-primary` (coral) and `.btn-secondary`
  variants, hover states.
- Fixed dark navbar (semi-transparent `rgba(51,51,51,0.9)`) that is transparent
  over the hero; a `.scrolled` class added past 50px scroll for contrast.
- Hero uses `background: url('../images/hero-bg.jpg') center/cover` plus a
  `::before` dark overlay (`rgba(0,0,0,0.5)`); hero content padded-top to clear
  the fixed navbar.
- Service cards and testimonial cards on white cards with subtle shadow,
   hover lift.
- Responsive breakpoints: **992px** (collapse two-column sections), **768px**
  (hide desktop nav links, show hamburger; stack CTA columns), **576px**
  (single-column services grid, smaller headings).

## JavaScript specification (`js/script.js`)

One `DOMContentLoaded` closure, plain DOM APIs, no libraries:

- Hamburger toggle: toggles `.nav-links.active`, swaps the icon between
  `fa-bars` and `fa-times`; clicking any nav link closes the menu and restores
  the icon.
- Scroll: past 50px add `.navbar.scrolled`, otherwise remove.
- Smooth scroll for every `a[href^="#"]`: `preventDefault`, compute target
  position minus navbar height (only when navbar is `position: fixed`), special
  case `#hero` scrolls to 0; `window.scrollTo({behavior:'smooth'})`.
- Contact form: validate all three fields non-empty, `alert()` a thank-you
  with the submitter's name, `reset()` the form.
- Footer: set `#currentYear` span to the current year.

## Workspace files

Include Google IDX / Firebase Studio config: `.idx/dev.nix` (nixpkgs
`stable-24.05`, no extra packages, previews enabled but unconfigured) and
`.vscode/settings.json` enabling IDX AI inline completion and codebase
indexing. These are dev-environment only.

## Design decisions to honor

1. **No build step, ever** — vanilla only; adding a framework requires a new
   decision record.
2. **Single page, anchor navigation** — all CTAs are in-page anchors; smooth
   scroll with navbar offset.
3. **Icons via Font Awesome 6 CDN**, map via Google Maps embed iframe — the
   only third-party runtime dependencies.
4. Images live in an untracked `images/` directory: `hero-bg.jpg`,
   `hostel-image-1.jpg`, `hostel-image-2.jpg`, `chiang-mai-culture.jpg`,
   `clean-hostel-area.jpg`, `comfortable-dorm-beds.jpg`, `favicon.ico`. Use
   unsplash-style placeholders if real assets are unavailable.

## Data model

There is none — no persistence, no API, no storage. The contact form is a
front-end stub. "State" is limited to DOM classes (`.active`, `.scrolled`) and
form field values.

## Acceptance criteria

- `python3 -m http.server` + open `index.html` renders a fully styled page with
  zero console errors (Font Awesome CDN reachable).
- Navbar: transparent over hero; dark `.scrolled` style after 50px scroll.
- Hamburger appears below 768px, opens the menu, icon swaps to X, any link
  click closes it.
- Every nav link and CTA smooth-scrolls to the right section with the heading
  not hidden behind the navbar.
- Services renders 8 icon cards in a responsive grid (4/2/1 columns across
  breakpoints).
- Contact form: submit with fields filled alerts and resets; empty fields
  alert a prompt to complete.
- Footer shows the current year.
- All layout survives 1200px → 375px viewport resizing without horizontal
  scrollbars.
