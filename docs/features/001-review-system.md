---
status: active
created: 2026-04-19
updated: 2026-04-19
---

# Feature 001 — Review system

Users post reviews of concerts they attended.

## MVP scope

- **Text review** (free-form, markdown TBD).
- **Star rating**: 0.5–5 in half-step increments (Letterboxd-identical).
- Either text or rating alone is a valid review; both together is ideal. A user who just wants to log "I went and it was good" can give 4 stars with no text.
- Only users whose UserConcert state for that concert is `attended` can write a review (see `../data/domain-model.md`).
- One review per (user, concert); editable.
- Review is public on user profile + concert page.

## Out of scope for MVP

- Media uploads (photos, videos).
- Per-song setlist rating (Setlist.fm angle — may come later).
- Comments/replies on reviews.
- Likes / "saw this too" reactions.
- Review language detection/translation.

## Open questions

- Do we require proof of attendance (ticket, geo, time window)? — no for MVP; honor-based.
- Past-dated reviews (logging old concerts) allowed? — yes, essential for diary feel.
- Rating display: average on concert page, histogram, or both?
- Rating-only reviews: do they show up in feed at same weight as text reviews, or deprioritized?

## Success signals

- Median review length > single sentence.
- > 30% of logged concerts have a written review (not just a check-in).
