# Recis

Letterboxd-for-concerts. Social-first platform where users log, review, and discover live music events. Argentina-first launch, natively bilingual (es + en).

## Design token rule — READ BEFORE WRITING CSS OR COMPONENTS

`docs/design/001-design-system.md` is the **single source of truth** for colors, typography, spacing, radii, and motion. The implementation lives in `frontend/src/styles/tokens.css`.

**Hard rules — violations MUST be fixed before merge:**
- No hex / rgb / hsl color literals outside `tokens.css`. Use tokens.
- No arbitrary Tailwind values for colors, spacing, font sizes, radii (no `bg-[#111]`, `text-[15px]`, `p-[13px]`, `rounded-[7px]`).
- No inline `style="..."` with literal values.
- No per-component CSS redefining tokens.
- **Mobile-first.** Every page and component must be designed for a 360px-wide viewport first, then enhanced at `sm` (640px), `md` (768px), `lg` (1024px) and up. Default Tailwind classes target mobile; use `sm:`/`md:`/`lg:` prefixes to add desktop-only behavior, never the reverse. Horizontal scroll is allowed only inside dedicated scroll containers (carousels) — never on the page itself.

To add a token: update `docs/design/001-design-system.md` first, then `tokens.css`, then use it.

## Living documentation rule — READ BEFORE CHANGING ANYTHING

`docs/` is **not optional reference material**. It is the source of truth for product vision, features, competitors, market, domain model, and architectural decisions.

**Every change that alters an aspect described in `docs/` MUST update the relevant doc in the same commit/PR as the code change.** No exceptions.

Concretely, before closing any task, ask:
- Did I change a feature's scope, behavior, or UX? → update `docs/features/`
- Did I change the data model (entities, relationships, fields)? → update `docs/data/domain-model.md`
- Did I make a non-trivial architectural/tech/UX trade-off? → add or update an ADR in `docs/decisions/`
- Did I learn something new about a competitor or the market? → update `docs/market/`
- Did I add/remove/change an SEO target? → update `docs/seo/`
- Did the product vision or positioning shift? → update `docs/vision/`

If a doc becomes wrong, **update or supersede it** — never leave it stale. Superseded docs stay in the repo with `status: superseded` + `superseded_by:` pointer in frontmatter. This way history is preserved but only active docs are treated as truth.

When in doubt: **update the doc first, then change the code.** Docs are the spec.

## Documentation index

See `docs/README.md` for the full map. Quick links:

- Vision & positioning → `docs/vision/`
- Feature specs → `docs/features/`
- Domain model & data sources → `docs/data/`
- Design system & tokens → `docs/design/`
- Competitors & market → `docs/market/`
- SEO keywords → `docs/seo/`
- Architectural decisions (ADRs) → `docs/decisions/`

## Current status

- **Phase:** pre-MVP, idea validation
- **Data:** mocked (see `docs/data/concert-data-sources.md`)
- **Frontend:** Astro + Svelte islands + Tailwind v4, hosted on Cloudflare Pages (ADR-0001, ADR-0005)
- **Backend:** NestJS + PostgreSQL on Railway (ADR-0004, ADR-0005)
- **Auth:** Google + Apple SSO via Passport — no email/password (ADR-0006)
- **Launch market:** Argentina
- **Languages:** es-AR and en, both native from day one
- **Monetization:** none until massive adoption (see `docs/decisions/ADR-0003-monetization.md`)

## Doc conventions

- Files are numbered (`001-`, `002-`…) within each folder for stable ordering.
- Every doc has frontmatter: `status`, `created`, `updated`, optional `supersedes` / `superseded_by`.
- ADRs are append-only: to change a decision, write a new ADR that supersedes the old one.
- Dates are absolute ISO (`YYYY-MM-DD`), never relative.
