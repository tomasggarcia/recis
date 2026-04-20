---
status: active
created: 2026-04-19
updated: 2026-04-19
---

# Feature 002 — Concert explorer

Discover upcoming concerts by city and country.

## MVP scope

- Browse upcoming concerts in user's city (default: inferred, overrideable).
- Browse upcoming concerts in user's country (Argentina).
- Filter by date range, genre (if artist genre known), venue.
- Concert detail page: artist(s), venue, date/time, tour (if part of one), reviews from past shows of same tour.

## Data

- MVP uses mocked data (see `../data/concert-data-sources.md`).
- Users can submit events (see `005-user-generated-events.md`) — key source during validation.

## Out of scope for MVP

- Personalized recommendations (based on follows/history) — fast-follow.
- Push/email alerts for followed artists.
- Map view.
- Ticket purchase deep-links (design for, don't build).

## Open questions

- Geo inference: IP-based? Ask on signup? Both?
- How strict is "in my city"? Radius? Metro area? Province-level fallback (Gran Buenos Aires)?
- Genre taxonomy — controlled vocab or free tags? Affects filtering quality.
