---
status: active
created: 2026-04-19
updated: 2026-04-19
---

# Feature 005 — User-generated events

During idea validation (no external data source yet), users can submit artists, venues, and concerts. This also doubles as a long-term community feature: coverage of underground/local shows that commercial feeds miss.

## MVP scope

- Create artist (if not already in DB).
- Create venue (if not already in DB).
- Create concert: artist(s) + venue + date/time + optional tour.
- Create tour: artist + name + date range (concerts attach to it).
- All submissions public immediately (no moderation queue at MVP — revisit).
- Submission attribution (who added it) visible on entity pages.

## Out of scope for MVP

- Edit history / versioning of entities.
- Moderation tools, reporting, merging duplicates (manual admin only for now).
- Festivals (multi-artist events with schedules) — future, see `../data/domain-model.md`.
- Approval/vouching workflow for new artists (trust system).

## Open questions

- Duplicate prevention: search-before-create UX is essential. How fuzzy?
- Abuse vector: spam / fake events. At what scale does this break? (Likely not at validation scale — monitor.)
- Canonical data quality: do we show an "unverified" badge for user-submitted vs. future imported data?

## Why this matters

- Solves the cold-start data problem without external dependencies.
- Builds community ownership from day one.
- Captures underground shows that Songkick/Bandsintown/Ticketek will never list.
