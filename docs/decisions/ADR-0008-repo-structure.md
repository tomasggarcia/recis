---
status: accepted
created: 2026-04-19
updated: 2026-04-19
---

# ADR-0008 — Repo structure: flat monorepo

**Status:** accepted.

## Decision

Single Git repo, flat layout with two app folders:

```
recis/
├── CLAUDE.md
├── docs/                  # living documentation (source of truth)
├── frontend/              # Astro + Svelte + Tailwind
├── api/                   # NestJS + Prisma + Postgres
├── package.json           # root
├── pnpm-workspace.yaml
└── tsconfig.base.json
```

## Rationale

- **Single source of truth** for product docs and both apps — one PR can change code and docs together, consistent with the living-docs rule.
- **Shared tooling:** one ESLint, one Prettier, one Tailwind if we ever render emails from the API, one TS base config.
- **Atomic changes:** a domain-model change in `docs/` + `api/prisma/schema.prisma` + `frontend/` consumer in the same commit.
- **Flat (no `packages/`):** we don't need shared libs yet. YAGNI. Adding `packages/shared` later is trivial.

## Package manager

**pnpm** with workspaces. Reason: fast, strict, good monorepo story.

## Deployment implications

- Cloudflare Pages: build root = `frontend/`, build cmd = `pnpm install && pnpm -F frontend build`.
- Railway: deploy root = `api/`, build cmd = `pnpm install --filter api... && pnpm -F api build`; start cmd = `pnpm -F api start:prod`.
- Both platforms are fine with pnpm + workspace filter flags.

## Open questions

- Do we eventually need `packages/shared` for DTO types shared between frontend and api? If yes, add in a new ADR when the pain is real.
- Where do Prisma-generated types live if frontend needs to know about them? Proposal: export narrow DTOs from api, never import Prisma types in frontend.

## Revisit criteria

- Shared code duplication becomes painful → add `packages/shared`.
- A third app appears (e.g., admin, mobile) → consider Turbo/Nx for task orchestration.