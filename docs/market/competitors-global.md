---
status: active
created: 2026-04-19
updated: 2026-04-19
---

# Competitors — global

Notes are initial/rough. Update as we learn more.

## Songkick
- URL: https://www.songkick.com
- Model: track artists → get alerts for concerts in your area. Ticketing affiliate revenue.
- Strengths: very large catalog; strong artist-following primitive.
- Weaknesses: weak social layer (no follow-other-users graph worth mentioning); reviews near-absent; public API mostly deprecated; UX stagnant.
- Gap we exploit: social graph + reviews + community-editable DB.

## Bandsintown
- URL: https://www.bandsintown.com
- Model: artist-alerting app, consumer + artist-tools side.
- Strengths: mobile-first, wide artist adoption, clean API (gated).
- Weaknesses: discovery-only; no review/diary layer; no user-to-user social.
- Gap we exploit: same as Songkick.

## Setlist.fm
- URL: https://www.setlist.fm
- Model: wiki-style archive of concert setlists; community-edited.
- Strengths: dense community, setlist data nobody else has, post-concert ritual.
- Weaknesses: dated UX; not discovery-focused; reviews exist but thin; no modern social graph.
- Gap we exploit: modern UX + follow graph; optionally integrate their setlist angle later.
- Note: closest philosophical neighbor to Recis — community-owned concert data.

## Last.fm
- URL: https://www.last.fm
- Model: music-listening scrobbling + event pages.
- Strengths: large legacy userbase, scrobble data.
- Weaknesses: events feature is a secondary layer; concert-going not the primary job.
- Overlap: minimal for live music; potential future integration (import favorite artists).

## Concert Archives / Concerty / similar niche apps
- URL: https://www.concertarchives.org (and peers)
- Model: personal concert-logging / diary.
- Strengths: closest in spirit to Recis ("Letterboxd for concerts" has been attempted).
- Weaknesses: small communities, dated UX, weak discovery, no modern social primitives, no LatAm focus.
- Gap we exploit: execution, design, community-first model, AR market.

## Letterboxd (reference, not competitor)
- URL: https://letterboxd.com
- Model: social film diary + review network.
- Why referenced: template for product shape — reviews, follows, lists, activity feed, public-by-default.
