# Recis

Letterboxd-for-concerts. Argentina-first, bilingual (es + en).

See `CLAUDE.md` for the living-docs rule and `docs/` for all product, domain, and architectural documentation.

## Repo layout

```
recis/
├── docs/        # living documentation — source of truth
├── frontend/    # Astro + Svelte + Tailwind
└── api/         # NestJS + Prisma + Postgres (not yet built)
```

## Prerequisites

- Node.js 20+
- pnpm 9+

## Setup

```bash
pnpm install
```

## Run prototype (frontend only)

```bash
pnpm dev
```

Frontend runs at http://localhost:4321. Prototype has mocked data, no backend, no auth — the logged-in state is simulated via a mock user.

## Build

```bash
pnpm build
```

## Docs

Start at [`CLAUDE.md`](./CLAUDE.md), then [`docs/README.md`](./docs/README.md).
