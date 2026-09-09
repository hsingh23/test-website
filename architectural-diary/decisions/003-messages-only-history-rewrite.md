# 003 — Messages-only history rewrite (2026-09-08)

- Date: 2026-09-08
- Status: accepted, completed

## Context

All three commits carried non-conforming messages: `init`, `fix css`,
`Create README.md` — none explained what or why. As part of a documentation
pass the messages were upgraded to conventional-commit standard. The repository
had no branches off `main`, no open PRs, and a clean tree — the cheapest moment
a rewrite will ever be.

## Decision

Rewrite messages only, preserving every tree byte-for-byte:

1. Backup branch `backup/pre-docs-20260908` created locally (never pushed).
2. Approved replacement messages written to `.git/newmsgs/<original-sha>`.
3. `git filter-branch --msg-filter` replaced messages where a file existed,
   `cat`-ing the original otherwise. Only `main` was rewritten.
4. Verified `main^{tree}` identical before/after and commit count unchanged
   (3); `git diff backup/pre-docs-20260908 main` empty.
5. Cleaned `refs/original/*`; pushed with `--force-with-lease` (accepted:
   `fe073db...cf61ab7`).

Old → new subjects: `init` → `feat: add initial Stamps Backpackers hostel
website`; `fix css` → `fix: correct stylesheet href from style.css to
styles.css`; `Create README.md` → `docs: add README with project title`.
No commit contained trailers (Co-Authored-By etc.), so none needed preserving.

## Consequences

**Positive:** `git log` is now self-explanatory; CHANGELOG can be generated
from history.

**Negative:** all hashes changed (`fe073db→cf61ab7`, `ae69fd6→632ddd1`,
`d18418b→ba41017`); stale clones must `git fetch && git reset --hard
origin/main` (or re-clone); any historical hash references elsewhere are dead.
The backup branch preserves pre-rewrite history locally on the author's
machine.
