---
status: draft
created: 2026-04-19
updated: 2026-04-19
---

# Domain model

Draft. Will harden as features solidify. **Any code change that alters entities or relationships MUST update this doc.**

## Mental model (important)

Three entities are commonly confused. They are **orthogonal**, not nested:

- **Venue** — a physical place (Luna Park, Niceto Club, Movistar Arena). Permanent. Over years, hosts thousands of concerts across many artists and tours.
- **Tour** — a named touring series by an artist (e.g. "Tan Biónica — Hola Mundo Tour 2026"). Has many concerts across many venues.
- **Concert** — a single scheduled performance: *artist(s) at one venue on one date*. A Concert belongs to exactly one Venue and optionally one Tour.

Analogy: Venue = cinema, Tour = film's release run, Concert = a specific screening.

Venue and Tour never reference each other directly. They meet through Concert.

## Core entities

### Artist
- id, name, slug, genres[], country, bio, image, submitted_by (user), created_at

### Venue
- id, name, slug, city, country, address, geo (lat/lng), capacity?, submitted_by, created_at
- A physical place. Independent of artists and tours.

### Tour
- id, name, artist_id (FK), start_date, end_date, description, submitted_by
- One tour → many concerts. Belongs to one artist (headliner).

### Concert
- id, artist_ids[] (≥1, headliner first), venue_id (FK), starts_at (datetime + tz), tour_id (nullable FK), title?, description, status (`scheduled` | `canceled` | `postponed` | `completed`), submitted_by, created_at
- A single scheduled performance. Supports co-bills via artist_ids[].

### Festival (future)
- Deferred post-MVP. A festival will be a multi-artist event with its own schedule of concerts. Likely modeled as a new entity referencing many concerts (or a "super-concert") — to be decided when we pick it up.

### User
- id, handle, display_name, email, city, country, language (es|en), created_at, bio, avatar

### UserConcert (library)
- user_id, concert_id, state (`saved` | `attended`), created_at, updated_at
- One row per (user, concert).
- `saved` = user added the concert to their library / wants to go in the future.
- `attended` = user went. Only `attended` unlocks the ability to write a review.
- Transition: a saved concert can become attended (after it happens). A user can mark attended directly for past concerts without having saved first (diary use case).

### Review
- id, user_id, concert_id, body (text), rating (0.5–5, half-steps), language, created_at, updated_at
- One review per (user, concert). Requires UserConcert state = `attended`.
- Both `body` and `rating` are supported; either is sufficient on its own (a user can log a rating without writing text, or vice versa — TBD in feature spec).

### Follow
- follower_id, followee_id, created_at
- Asymmetric. A follow B does not imply B follows A.

## Key relationships

- Tour 1 — N Concert
- Artist M — N Concert (via join table for co-bills)
- Venue 1 — N Concert
- User 1 — N UserConcert — 1 Concert
- User 1 — N Review — 1 Concert (review requires matching UserConcert with state = `attended`)
- User M — N User (via Follow)

## Open structural questions

- Slug collisions across entity types (artist "X" vs venue "X")? → Separate slug spaces per entity type.
- Timezone storage: store UTC + venue tz alongside? Leaning yes.
- Multi-night residencies (e.g., 5 sold-out nights at Luna Park): each night = its own Concert, grouped by Tour. No separate Residency entity needed at MVP.
- Can a Concert exist without a Tour? Yes — many local/underground shows are one-offs, not part of a tour.
- Rating: require both rating and text, or allow either? See `../features/001-review-system.md`.
