---
status: accepted
created: 2026-04-19
updated: 2026-04-19
---

# ADR-0001 — Frontend stack

**Status:** accepted.

## Context

Recis is a content-heavy, SEO-sensitive social web app. Each artist, venue, concert, tour, user, and review page should be server-rendered for SEO. We need strong i18n (es + en native — see ADR-0002). Interactivity is bounded: follow button, save button, review editor, feed filters. No heavy real-time UI at MVP.

## Options considered

### Astro (+ Svelte islands) — chosen
- **Pros:** Zero-JS-by-default = great SEO and lightweight pages; SSR and static both supported; island architecture means interactive components ship JS only where needed; first-class i18n; component framework is per-island (Svelte for us); ideal for content-dominant products.
- **Cons:** Forms/mutations less ergonomic than SvelteKit's form actions — handled via Astro Actions (typed server endpoints); less cohesive story for heavily interactive pages (feed with live updates) — not a concern at MVP.

### SvelteKit
- **Pros:** One coherent framework for SSR + interactivity; excellent form actions; clean mental model.
- **Cons:** Ships more JS by default than Astro for equivalent content pages; less content-site ergonomic; we'd be paying for interactivity we don't need on most pages.

### Next.js
- **Pros:** Largest ecosystem.
- **Cons:** Heavier than needed; RSC complexity unjustified for our surface; bundle weight works against SEO moat.

## Decision

**Astro as the framework, Svelte for interactive islands.**

Rationale: most Recis pages are content (artist/venue/concert/tour/review/profile) and win on SSR + minimal JS. Interactivity is bounded and island-shaped. SEO is a core moat; Astro's bundle story is the right alignment.

## Implications

- Routing: Astro file-based; locale-prefixed routes for i18n (`/es/...`, `/en/...`).
- Mutations: Astro Actions for typed server endpoints (follow, save, review submit, event creation).
- OG card generation: Satori (`@vercel/og` or equivalent) — works cleanly in Astro.
- Styling: **Tailwind** (v4).
- Hosting: Cloudflare Pages (see ADR-0005).
- Backend / database: NestJS + Postgres on Railway (see ADR-0004, ADR-0005).

## Consequences

- If feed/notifications become heavily real-time later, we either (a) upgrade the feed route to a larger Svelte island, or (b) revisit with a new ADR. Not a migration risk for the rest of the app.
- Team must be comfortable using Svelte for islands. Low cost — Svelte is simple.

## Revisit criteria

- If a major feature turns out to require app-wide heavy interactivity (unlikely).
- If Astro's form/mutation story fails to scale with our needs.