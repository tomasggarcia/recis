---
status: draft
created: 2026-04-19
updated: 2026-04-19
---

# Concert data sources

**Status:** this is the trunk decision of the product. Currently unresolved. MVP will run on mocked + user-submitted data until validation proves demand.

## Current approach (pre-MVP)

1. **Mocked dataset** — a seed file of realistic AR concerts (artists, venues, tours, dates) to let us design and test UX without an external dependency.
2. **User-generated events** — see `../features/005-user-generated-events.md`. Users can submit artists, venues, concerts, tours. This is both validation-phase infill and a long-term community feature.

## Candidate sources (future evaluation)

### Global / APIs
- **Bandsintown API** — likely primary candidate for touring-artist coverage. Needs license review.
- **Songkick API** — largely deprecated for public developer access; avoid as primary.
- **Setlist.fm API** — post-concert data (setlists, past shows); complements but doesn't replace upcoming.
- **MusicBrainz** — canonical artist metadata (IDs, disambiguation). Use for normalizing artist entity.

### Argentina-specific
- **Ticketek AR, AllAccess, Enigma, Livepass** — ticketing sites. No public APIs; scraping is legally grey and fragile. Consider partnerships later.
- **mapsound.ar** — AR concert discovery site. Evaluate: data source partnership, API, or competitive reference (see `../market/competitors-argentina.md`).
- **Indiehoy, Silencio** — editorial listings; useful for underground/indie scene not on ticketing platforms.

## Principles

- User submissions are first-class, not second-class. Even post-API integration, community data remains.
- We should own a canonical artist/venue graph (not just proxy an external ID) to avoid lock-in.
- Any external source integration gets its own ADR when the time comes.

## Open questions

- Legal: can we legally ingest/display data from AR ticketing sites? Needs review when we get there.
- Dedup strategy when external feed and user-submitted entries overlap.
- Coverage gap: will AR touring-band coverage from Bandsintown be dense enough, or mostly empty for local scenes?
