# Recis — documentation index

Source of truth for product, market, domain, and architecture. See `../CLAUDE.md` for the living-docs rule.

## Vision
- [001 — Product vision](vision/001-product-vision.md)
- [002 — Positioning](vision/002-positioning.md)

## Features
- [001 — Review system](features/001-review-system.md)
- [002 — Concert explorer](features/002-concert-explorer.md)
- [003 — Social graph (follow)](features/003-social-graph.md)
- [004 — External sharing](features/004-share-external.md)
- [005 — User-generated events](features/005-user-generated-events.md)

## Domain & data
- [Domain model](data/domain-model.md)
- [Concert data sources](data/concert-data-sources.md)

## Design
- [001 — Design system (tokens)](design/001-design-system.md)
- [002 — Component guidelines](design/002-component-guidelines.md)

## Market
- [Competitors — global](market/competitors-global.md)
- [Competitors — Argentina](market/competitors-argentina.md)
- [Market analysis — Argentina](market/market-analysis-ar.md)

## SEO
- [Keywords — es-AR](seo/keywords-es-ar.md)
- [Keywords — en](seo/keywords-en.md)

## Architectural Decision Records (ADRs)
- [ADR-0001 — Frontend stack](decisions/ADR-0001-stack-choice.md) — accepted (Astro + Svelte islands + Tailwind)
- [ADR-0002 — Native bilingual (es + en)](decisions/ADR-0002-i18n.md) — accepted
- [ADR-0003 — No monetization pre-adoption](decisions/ADR-0003-monetization.md) — accepted
- [ADR-0004 — Backend stack (NestJS + Postgres)](decisions/ADR-0004-backend-stack.md) — accepted
- [ADR-0005 — Hosting (Cloudflare Pages + Railway)](decisions/ADR-0005-hosting.md) — accepted
- [ADR-0006 — Auth (Google + Apple via Passport)](decisions/ADR-0006-auth.md) — accepted
- [ADR-0007 — ORM (Prisma)](decisions/ADR-0007-orm.md) — accepted
- [ADR-0008 — Repo structure (flat monorepo)](decisions/ADR-0008-repo-structure.md) — accepted

## Frontmatter template

```yaml
---
status: active          # active | draft | superseded
created: 2026-04-19
updated: 2026-04-19
supersedes: null        # path to older doc if any
superseded_by: null     # path to newer doc if any
---
```
