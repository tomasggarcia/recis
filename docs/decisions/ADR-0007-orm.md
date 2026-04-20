---
status: accepted
created: 2026-04-19
updated: 2026-04-19
---

# ADR-0007 — ORM: Prisma

**Status:** accepted.

## Decision

Use **Prisma** as the ORM for the NestJS + PostgreSQL backend.

## Rationale

- **Reliable types:** generated client enforces schema at compile time; hard to write queries against columns that don't exist.
- **Migration workflow:** `prisma migrate` is the most robust, battle-tested migration tooling in the Node ecosystem.
- **Declarative schema:** `schema.prisma` is the single source of truth for DB shape, easy to review in PRs.
- **Great DX:** Prisma Studio for DB browsing during dev; clear docs; large community.
- **NestJS integration:** straightforward via a `PrismaModule` / `PrismaService` pattern — widely documented.

## Alternatives considered

### TypeORM
- Historically the "default" with NestJS, but has persistent type-safety bugs, weaker migration story, and slow maintenance. Many teams migrate off it. Rejected.

### Drizzle
- Lighter runtime, SQL-first, excellent types. Younger ecosystem, less batteries-included around migrations and tooling. Strong for a v2, but Prisma is faster to MVP. Rejected for now.

### Raw SQL + query builder (Kysely, etc.)
- Maximum control, minimum ORM overhead. Overkill for current scope; harder onboarding.

## Implications

- `api/prisma/schema.prisma` becomes part of the domain-model source of truth alongside `docs/data/domain-model.md`. Both must stay in sync — see living-docs rule in `CLAUDE.md`.
- Migrations run in CI/CD before app start on Railway.
- If at some point Prisma's generated client bundle size or performance becomes a concern, re-evaluate with a new ADR.

## Revisit criteria

- Significant perf regressions caused by Prisma's generated client.
- Need for query patterns Prisma can't express cleanly (unlikely at our scope).