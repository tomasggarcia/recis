---
status: active
created: 2026-04-19
updated: 2026-04-19
---

# Design system — tokens

**This file is the single source of truth for visual tokens.** Any color, type size, spacing, radius, or motion value used in the frontend MUST come from the tokens defined here. Ad-hoc literals (hex colors, `text-[17px]`, `m-[13px]`) are forbidden. If you need a new token, add it here first, then use it.

Implementation: Tailwind v4 `@theme` block in `frontend/src/styles/tokens.css`. Token names below map 1:1 to CSS custom properties (`--color-bg`, etc.), which Tailwind v4 exposes as utility classes (`bg-bg`, `text-text-muted`, etc.).

## Aesthetic direction

- Dark-first. Inspired by Uber's marketing site: pure black canvas, white primary text, minimal chrome, sharp geometry, generous whitespace.
- Minimal color. No gradients, no decorative illustrations at MVP.
- Borders over shadows on dark surfaces.
- Sharp-ish corners (4–8px) — not pill shapes, not square.
- Typography does the heavy lifting for hierarchy.

## Colors (dark theme — MVP default)

### Surfaces
| Token | Value | Use |
|-------|-------|-----|
| `--color-bg` | `#000000` | Page background |
| `--color-surface-1` | `#0a0a0a` | Cards, elevated panels (baseline) |
| `--color-surface-2` | `#141414` | Elevated above cards (modals, popovers) |
| `--color-surface-3` | `#1f1f1f` | Hover states |

### Borders
| Token | Value | Use |
|-------|-------|-----|
| `--color-border` | `#2a2a2a` | Default border |
| `--color-border-strong` | `#3d3d3d` | Focus, emphasized border |

### Text ("ink")
Named `ink` instead of `text` to avoid collision with Tailwind's `text-*` utility naming convention.

| Token | Value | Use |
|-------|-------|-----|
| `--color-ink` | `#ffffff` | Primary text |
| `--color-ink-muted` | `#a3a3a3` | Secondary text, labels |
| `--color-ink-subtle` | `#6b6b6b` | Tertiary, captions, placeholders |
| `--color-ink-inverse` | `#000000` | Text on white/accent surfaces |

Utility classes: `text-ink`, `text-ink-muted`, `text-ink-subtle`, `text-ink-inverse`.

### Accent
| Token | Value | Use |
|-------|-------|-----|
| `--color-accent` | `#ffffff` | Primary action surface (white-on-black buttons, Uber style) |
| `--color-accent-ink` | `#000000` | Text on accent |

Defer brand-color accent to post-MVP.

### Status
| Token | Value | Use |
|-------|-------|-----|
| `--color-success` | `#22c55e` | Confirmations |
| `--color-warning` | `#eab308` | Warnings |
| `--color-danger` | `#ef4444` | Errors, destructive |
| `--color-info` | `#3b82f6` | Informational |

Status colors appear sparingly — mostly for icons and inline feedback, not large fills.

## Typography

### Font family
- Primary: **Inter**, variable, weights 400–700.
- Fallback stack: `-apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif`.
- Monospace (for things like setlist times, ticket codes): `ui-monospace, SFMono-Regular, Menlo, monospace`.

### Scale
| Token | Size | Line height | Use |
|-------|------|-------------|-----|
| `--text-xs` | 12px | 1.4 | Captions, labels |
| `--text-sm` | 14px | 1.5 | Secondary body |
| `--text-base` | 16px | 1.5 | Body |
| `--text-lg` | 18px | 1.4 | Lead paragraphs |
| `--text-xl` | 20px | 1.3 | Subheads |
| `--text-2xl` | 24px | 1.25 | H3 |
| `--text-3xl` | 32px | 1.2 | H2 |
| `--text-4xl` | 48px | 1.1 | H1 |
| `--text-5xl` | 64px | 1.05 | Hero / display |

### Weights
- 400 Regular — body
- 500 Medium — UI labels
- 600 Semibold — subheads, buttons
- 700 Bold — headings, emphasis
- No italics in body copy (reserve for quoted review excerpts).

## Spacing

Base unit: **4px**. Scale matches Tailwind defaults; don't invent arbitrary values.

`0, 1 (4px), 2 (8px), 3 (12px), 4 (16px), 6 (24px), 8 (32px), 12 (48px), 16 (64px), 24 (96px), 32 (128px)`

## Radius

| Token | Value | Use |
|-------|-------|-----|
| `--radius-none` | 0 | Dividers, edges |
| `--radius-sm` | 4px | Buttons, inputs, small chips |
| `--radius-md` | 8px | Cards (default) |
| `--radius-lg` | 12px | Modals, large panels |
| `--radius-full` | 9999px | Avatars only |

No pill-shaped buttons at MVP.

## Motion

| Token | Value | Use |
|-------|-------|-----|
| `--duration-fast` | 120ms | Hover, focus transitions |
| `--duration-base` | 200ms | Default |
| `--duration-slow` | 320ms | Larger panels, modals |

Default easing: `cubic-bezier(0.2, 0.8, 0.2, 1)` (smooth ease-out). No spring/bounce.

Respect `prefers-reduced-motion` — disable non-essential animation.

## Shadows

Minimal on dark. Prefer borders. If used:

| Token | Value | Use |
|-------|-------|-----|
| `--shadow-sm` | `0 0 0 1px var(--color-border)` | Card default |
| `--shadow-md` | `0 8px 24px rgba(0,0,0,0.5)` | Modal, popover |

## Breakpoints & responsive strategy

Standard Tailwind:
- `sm` 640px
- `md` 768px
- `lg` 1024px
- `xl` 1280px
- `2xl` 1536px

**Mobile-first is mandatory.** Design reference viewport is 360×640. Rules:

- Write default classes for mobile; add `sm:` / `md:` / `lg:` prefixes to enhance upward. Never the reverse (no `max-sm:`-style overrides as the primary path).
- Layouts stack vertically by default; use `md:flex-row` or `md:grid-cols-*` to branch at breakpoints.
- Touch targets ≥ 44×44px (px-4 py-2 on buttons at minimum).
- **No horizontal page scroll.** Viewport overflow is forbidden. Horizontal scroll is allowed only inside explicit scroll containers (carousels).
- Use viewport-relative units (`vw`) or `min()`/`max()` for card widths inside carousels so they scale across phones without breakpoints.
- Test every new page/component at 360px width before calling it done.

## Implementation file

Single file: `frontend/src/styles/tokens.css`, imported once in the root Astro layout.

```css
@import "tailwindcss";

@theme {
  --color-bg: #000000;
  --color-surface-1: #0a0a0a;
  /* ...etc, all tokens above... */
}
```

Tailwind v4 auto-generates utility classes from `@theme` values.

## Forbidden patterns

- Hex / rgb / hsl literals in component files. Only in `tokens.css`.
- Arbitrary Tailwind values for colors, spacing, font sizes, radii (`bg-[#111]`, `text-[15px]`, `p-[13px]`).
- Inline styles with literal values.
- Per-component CSS that re-defines tokens.

## When to add a new token

- The value will be reused in ≥2 places OR represents a semantic role.
- You've checked no existing token fits.
- You update this doc first, then use the token in code.

One-off values for a single decorative element can use existing tokens creatively or add a new token — never hardcode.