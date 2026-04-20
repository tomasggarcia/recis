---
status: active
created: 2026-04-19
updated: 2026-04-19
---

# Feature 003 — Social graph (follow)

Asymmetric follow, Letterboxd-style.

## MVP scope

- User A can follow user B without B's approval (public profiles by default).
- User profile shows: concerts logged, reviews, followers, following.
- Home feed: reviews and library activity (saves, attendances) from users I follow.
- "See concerts my friends attended" view — list of concerts attended by people I follow.
- "See concerts my friends saved" view — list of upcoming concerts saved by people I follow (aka what the scene is excited about).

## Out of scope for MVP

- Private profiles / locked accounts.
- Blocking / muting.
- Group follows (scenes, cities, venues as follow targets) — interesting future feature.
- Friend suggestions based on concert overlap.

## Open questions

- User ↔ concert states simplified to `saved` and `attended` (see `../data/domain-model.md`). No separate "interested" / "going" intermediate.
- Display of reviews in feed: chronological, algorithmic, or hybrid? MVP = chronological.
