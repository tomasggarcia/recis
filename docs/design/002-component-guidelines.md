---
status: draft
created: 2026-04-19
updated: 2026-04-19
---

# Component guidelines

Draft. Will expand as we build the prototype.

## Principles

- **Tokens only.** Every visual property via tokens from `001-design-system.md`.
- **Small API surface.** Components expose variants, not arbitrary style props.
- **Accessibility by default.** Every interactive element is keyboard-reachable, has focus state, semantic HTML.
- **Islands are thin.** Prefer static Astro components. Reach for Svelte only when state or events are needed.

## Core primitives (MVP)

### Button
Variants: `primary` (white on black, Uber-style), `secondary` (outlined), `ghost` (text only), `danger`.
Sizes: `sm`, `md` (default), `lg`.
Always has: focus ring, disabled state, loading state.

### Input / Textarea
Dark surface, border on idle, stronger border on focus, muted placeholder.
Required, error, and disabled states.

### Card
`surface-1` background, `border` border, `radius-md` corners, `p-6` default padding.
Hover: lift to `surface-3`.

### Avatar
Circular (`radius-full`). Sizes: `sm 32px`, `md 48px`, `lg 80px`. Fallback: user initials on `surface-2`.

### Rating (stars)
0.5–5 half-step display. Interactive variant for review editor.
White fill on filled stars, `border-strong` for unfilled.

### Badge / Chip
Small, `text-xs`, `surface-2` background, `radius-sm`. Used for genres, statuses.

### Nav
Top nav: black, border-bottom. Minimal, text-only links + auth button.

## Layout

- Max content width: `1200px` desktop.
- Horizontal gutters: `16px` mobile, `24px` tablet, `32px` desktop.
- Vertical rhythm: multiples of 4px spacing tokens.

## Accessibility checklist (per component)

- [ ] Keyboard: reachable via Tab, operable via Enter/Space where appropriate.
- [ ] Focus: visible focus ring using `--color-border-strong` or `--color-accent`.
- [ ] ARIA: semantic role if not covered by native HTML.
- [ ] Contrast: text ≥ 4.5:1 against its background.
- [ ] Reduced motion: honor `prefers-reduced-motion`.

## Out of scope (MVP)

- Light theme (plan for it structurally; don't build it yet).
- Animation library (Motion/Framer). Use CSS transitions.
- Icon library decision — TBD. Candidates: Lucide (clean, MIT), Tabler. Pick one, stick with it.