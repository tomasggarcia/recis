---
status: accepted
created: 2026-04-19
updated: 2026-04-19
---

# ADR-0004 — Backend stack: NestJS + Postgres

**Status:** accepted.

## Context

Recis needs a backend for user data, social graph, reviews, events, and auth. We want:
- A familiar, well-structured server framework with good patterns for modular growth.
- A relational DB for the domain model (users, artists, venues, tours, concerts, reviews, follows, user-concert library) — relations are dense and joins matter.
- No vendor lock-in at the data layer.
- Good Railway deployment story.

## Decision

- **Framework:** NestJS (Node.js, TypeScript).
- **Database:** PostgreSQL.
- **ORM:** TBD (Prisma vs. TypeORM vs. Drizzle) — follow-up ADR. Leaning **Prisma** for DX + migration story, or **Drizzle** for lighter runtime and SQL-first feel.
- **Validation:** `class-validator` + `class-transformer` (NestJS idiomatic).
- **API shape:** REST for MVP; can add tRPC or GraphQL later if client needs grow. REST is simpler for Astro consumption.

## Rationale

- NestJS gives us DI, modules, guards, interceptors — structure scales as the domain grows without reinvention.
- Postgres handles the relational domain cleanly; also gives us JSONB and full-text search if needed later (AR-accent-aware search).
- TypeScript end-to-end (Astro frontend + NestJS backend) enables shared types for DTOs if we want them.

## Alternatives considered

- **Fastify / Express directly** — lighter but we'd reinvent the structure NestJS gives us for free.
- **Hono on Bun/Node** — fast, lean, but less batteries-included.
- **Supabase (backend-as-a-service)** — faster to MVP but harder to shape complex domain logic and pulls us into their ecosystem; rejected per user preference for self-managed NestJS + Postgres.

## Implications

- Hosting: Railway for backend + DB (see ADR-0005).
- Auth: Passport strategies for Google + Apple (see ADR-0006).
- Migrations: must be automated and part of deploy pipeline.
- Background jobs: not needed at MVP; if/when we add emails or external syncs, use BullMQ (Redis on Railway) or similar.

## Revisit criteria

- If request volume makes Node/NestJS overhead a cost concern (unlikely at our scale).
- If a specific domain pattern (real-time) pushes us toward another stack — we'd likely add a service, not replace.