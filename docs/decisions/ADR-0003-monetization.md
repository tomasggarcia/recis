---
status: accepted
created: 2026-04-19
updated: 2026-04-19
---

# ADR-0003 — No monetization pre-adoption

**Status:** accepted.

## Context

Recis is a social/community product. Network effects and trust are the core moat. Introducing monetization before product-market fit risks:
- Distorting product decisions toward revenue over user value.
- Scaring off early users in a free-app-culture market (AR).
- Wasting engineering on payments/billing before we know what people want.

## Decision

**No monetization until massive adoption.** Free, no ads, no paid tiers, no affiliate-first design at launch.

## What this does NOT forbid

- Designing the schema so affiliate ticket links *could* slot in later (store `ticket_url` on Concert).
- Keeping OG/share infrastructure in case we want viral distribution for growth.
- Accepting donations/sponsorship later if that materializes organically.

## Revisit criteria

Reopen this ADR when any of:
- MAU crosses a threshold where infra cost becomes non-trivial.
- Users explicitly ask to pay (Pro features, etc.).
- We identify a specific revenue model that aligns with (not undermines) the community mission.

## Consequences

- Runway is founder-funded. Keep infra cheap (Cloudflare/Supabase/Hetzner tier thinking).
- No payments integration work in backlog.
- Product decisions judged purely on user value and growth, not revenue.
