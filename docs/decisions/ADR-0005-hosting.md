---
status: accepted
created: 2026-04-19
updated: 2026-04-19
---

# ADR-0005 — Hosting: Cloudflare Pages + Railway

**Status:** accepted.

## Decision

- **Frontend (Astro):** deployed as static/SSR on **Cloudflare Pages**.
- **Backend (NestJS) + Postgres:** deployed on **Railway**.

## Rationale

- Cloudflare Pages: global edge CDN, free tier generous, excellent Astro integration, good latency to AR via São Paulo / Miami PoPs.
- Railway: simple Node + managed Postgres, predictable pricing, good DX, acceptable latency for AR (us-west / us-east regions — to be measured; if needed, we can consider São Paulo providers later).
- Clear separation: frontend is globally cached and cheap; backend is a small long-running service.

## Domain strategy (important)

To keep auth and API cookies clean, both tiers MUST share an apex domain from day one:

- `recis.app` (or final name) → Cloudflare Pages (frontend).
- `api.recis.app` → Railway (backend).

With shared apex:
- Session cookies: `Domain=.recis.app; SameSite=Lax; Secure; HttpOnly`.
- No `SameSite=None` gymnastics.
- Cleaner CORS (same-site).

If we ever need to split apex domains (e.g., for white-label or regional splits), revisit with a new ADR.

## Alternatives considered

- **Vercel** for frontend: great Astro support, but CF Pages is cheaper and we're already in the CF ecosystem for DNS/CDN.
- **Fly.io / Render** for backend: both fine; Railway chosen for simplicity and already-on-the-platform convenience.
- **Supabase / Neon** for DB: managed Postgres, viable. Revisit if Railway's DB offering gets noisy.

## Implications

- Environment variables and secrets live in Railway for backend, CF Pages for frontend.
- CI/CD: push-to-deploy on both (GitHub integrations).
- Observability: Railway logs + an external APM (e.g., Sentry, Axiom) — to be decided later.

## Revisit criteria

- Significant AR user latency complaints → evaluate São Paulo-region providers.
- Railway DB running hot → move to managed Postgres (Neon/Supabase DB).
- Costs grow materially → re-evaluate.