# malsookism-design

Design system, tokens, poster template rules and workflow docs for
**@malsookism** — a public design gym: two design-concept posts a day,
**09:00 and 18:00 WIB**, cross-posted to Instagram and Threads.

One concept, rendered hard, twice a day. Disposable bodies, permanent signal.
Every post is a legible idea in one second: one huge word, one figure/object,
one acid color field.

First artifact: Day 1 Marathon graphic-retro-futurism poster (2026-12-27) —
an original concept study, not official Marathon art. Graphic retro-futurism
DNA (bold corporate color-blocking, huge condensed type, barcodes,
glitch-dissolve) is executed originally, never copying a studio's key art,
logos or type treatments.

## What's in here

| File | What |
|---|---|
| [`DESIGN_SYSTEM.md`](DESIGN_SYSTEM.md) | Full system v1.0 — positioning, palette, type, grid, components, poster template, motion/glitch, voice, do/don't |
| [`tokens.css`](tokens.css) | Design tokens as CSS custom properties (+ dark variant) |
| [`tokens.json`](tokens.json) | Same tokens, DTCG-style JSON |
| [`docs/WORKFLOW.md`](docs/WORKFLOW.md) | Daily 09:00/18:00 pipeline and tool stack |

## Palette

| Token | Hex | Role |
|---|---|---|
| `--acid` | `#C8F31D` | Primary field — the scroll-stopper |
| `--paper` | `#F2EFE6` | Off-white base / counter-field |
| `--ink` | `#0B0B0B` | Type, outlines, figure bodies |
| `--signal` | `#E63A2E` | Signal red — one hot element per composition max |
| `--electric` | `#2B3BFF` | Electric blue — cold counterweight, links |
| `--glitch-magenta` | `#FF2EA6` | Glitch pixels only, ≤2% of frame |
| `--glitch-cyan` | `#19E3FF` | Glitch pixels / data traces only, ≤2% |
| `--muted` | `#6E6A5E` | Small print on paper |

Ratio per composition ≈ 45% acid-or-paper field / 35% ink+figure /
15% counter-field / 5% accents combined. Ink on acid and ink on paper pass
WCAG AA. One acid field per screen/post — if everything is acid, nothing is.

## Typography (free / Google Fonts only)

| Role | Font | Usage |
|---|---|---|
| Display | **Anton** | Huge condensed poster words, headlines. Uppercase, leading 0.9, crop at edges freely |
| Body / UI | **Space Grotesk** | Captions, web body, buttons, card titles |
| Mono / labels | **Space Mono** | Eyebrows, timestamps, small print. Uppercase, tracked |

No paid fonts, ever. Square corners, 2px ink borders, hard offset shadows,
flat fields — no gradients, no glass.

## Poster template rule: topic invents its own terms

Posters (1080×1350, 4:5) are **NOT branded malsookism** — no `MALSOOKISM`
wordmark, no `M//` mark on the poster face. Each topic invents its own
fictional brand terms, generated from the concept:

- **Series name** — e.g. Shell Protocol, Rain Service
- **Codename** — e.g. `RS-001A`
- **Mark** — e.g. `RS//`, `VELD//9`
- **Eyebrow, hook line, footer credits, hashtags** — all in the topic's voice

The malsookism identity lives in the account, the caption and this system —
not on the poster. Template layouts: Split / Full acid / Ink top, with crop
marks, vertical codename strip, outlined day index and barcode tear-off strip.

## Daily workflow

09:00 and 18:00 WIB, every day, on Instagram + Threads **@malsookism**:

1. Concept of the slot is chosen (research the reference/design language first).
2. Render/design it — Blender for 3D/poster renders, Penpot for editable
   canvas layout and SVG/PDF/PNG export.
3. Show the exact render + caption for approval.
4. Post/schedule only after approval of that exact version. Threads text is
   capped at 500 chars, so the caption is shortened there when needed.

Full pipeline and tool notes: [`docs/WORKFLOW.md`](docs/WORKFLOW.md).

## Tool stack

- **Blender MCP** (official Blender Lab MCP) — procedural renders/posters
- **ui-ux-pro-max** skill — style, color and typography decisions
  (Brutalism match, variance 8 / motion 6 / density 5)
- **Font MCP** — typography advisory, **free/Google fonts only**
  (paid-font hunting disabled and stays disabled)
- **Penpot MCP** (official `@penpot/mcp`) — free editable canvas +
  SVG/PDF/PNG export; Figma MCP canvas writing needs a paid seat, so
  Penpot is the free route. Note: Penpot does not export `.fig` files.

## Do / Don't

**Do:** huge type, flat acid fields, hard shadows, square corners, mono
labels, one hot accent, crop words, show process, keep the streak.
**Don't:** gradients, blur/glass, rounded pill UI, beige minimalism,
purple-neon gaming cliché, copying key art/logos, paid fonts, emoji icons,
posting without approval of the exact render + caption.
