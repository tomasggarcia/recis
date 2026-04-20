---
status: active
created: 2026-04-19
updated: 2026-04-19
---

# Feature 004 — External sharing

Share attended concerts + reviews to external social networks.

## MVP scope

- "Share" button on a review/concert-log generates a pre-filled post for:
  - Instagram (story — via image + deep link; Instagram has no direct text-post API).
  - Twitter/X (text + link).
  - WhatsApp (text + link).
- Open Graph / Twitter Card meta tags on concert and review pages so shared links render rich previews.
- Optional shareable auto-generated image card (artist, venue, date, user's rating/review excerpt).

## Out of scope for MVP

- Native Facebook sharing (low ROI for target demo).
- Posting via OAuth on user's behalf (complex, trust-heavy — only add once brand established).
- Cross-posting automation ("always post to X when I review").

## Open questions

- Image card: server-side rendered (Satori/@vercel/og) or client canvas? Affects stack decision (ADR-0001).
- Localized card text — language follows review language? User preference?
