# malsookism — Design System v1.0

Daily design practice of Ollie (@malsookism): two design-concept posts a day,
09:00 and 18:00 WIB. Blender renders, poster studies, web/branding concepts.
First artifact: Day 1 Marathon graphic-retro-futurism poster (2026-12-27).

Built with ui-ux-pro-max skill (Brutalism style match, variance 8 / motion 6 /
density 5) + Font MCP advisory (free/Google fonts only). Graphic
retro-futurism DNA — bold corporate color-blocking, huge condensed type,
barcodes, glitch-dissolve — executed originally, never copying a studio's
key art, logos, or type treatments.

## 1. Brand positioning

- **What:** a public design gym. One concept, rendered hard, twice a day.
  Disposable bodies, permanent signal.
- **Who for:** game-design / 3D / poster-design nerds who scroll fast and
  stop for type + color, not polish.
- **Promise:** every post is a legible idea in 1 second: one huge word, one
  figure/object, one acid color field.
- **Personality:** loud, systematic, a little unhinged. Corporate-brutalist
  on the surface, handmade underneath (procedural Blender, visible seams OK).
- **Not:** minimalist beige portfolio, AI-slop gradient mush, fan-art copy.

## 2. Logo / wordmark

Text-based, no icon needed:

- Primary wordmark: `MALSOOKISM` in Anton, uppercase, tracking -0.01em,
  ink on acid, or acid on ink. Cropping the wordmark at frame edges is
  allowed and encouraged on posters.
- Short mark: `M//` or `MSK—09/18` (the twice-daily cadence as a badge).
- Avatar/profile: acid square, black `M//` centered, 12% padding.
- Clear space = height of the `M`. Never outline, gradient, or drop-shadow
  the wordmark. Glitch-slice it only on posters, never on profile/avatar.

## 3. Color palette

| Token | Hex | Role / usage |
|---|---|---|
| `--acid` | `#C8F31D` | Primary field. Poster top halves, hero blocks, primary buttons (ink text on acid). The scroll-stopper. |
| `--paper` | `#F2EFE6` | Off-white base. Poster bottom halves, page background, cards. |
| `--ink` | `#0B0B0B` | Type, outlines, figure bodies. Default text on acid/paper. |
| `--signal` | `#E63A2E` | Signal red. Shoulder-panel accent, alerts, one hot element per composition max. |
| `--electric` | `#2B3BFF` | Electric blue. Secondary accent, links, lower-body/cold counterweight to signal red. |
| `--glitch-magenta` | `#FF2EA6` | Glitch pixels only, ≤2% of frame. Never a field color. |
| `--glitch-cyan` | `#19E3FF` | Glitch pixels / data traces only, ≤2% of frame. |
| `--muted` | `#6E6A5E` | Small print, captions metadata on paper. |
| `--line` | `#0B0B0B` | Borders are ink, 2px. No gray hairlines. |

Rules:
- Ratio per composition ≈ 45% acid-or-paper field / 35% ink+figure /
  15% paper-or-acid counter-field / 5% signal+electric+glitch combined.
- Text contrast: ink on acid and ink on paper both pass WCAG AA easily;
  paper on electric passes for large text; never acid text on paper,
  never signal text on acid (vibrates, fails).
- Dark variant: ink background, paper type, acid stays acid. Signal and
  electric lighten 10% (`#FF5747`, `#5A6BFF`) for contrast on ink.
- One acid field per screen/post. If everything is acid, nothing is.

## 4. Typography (all free / Google Fonts)

Chosen via Font MCP `setup_font_config` (free-font setup code) + ui-ux-pro-max
typography catalog (condensed display pairing, Space Grotesk kinetic
brutalism, Space Mono brutalist raw).

| Role | Font | Weights | Usage |
|---|---|---|---|
| Display | **Anton** | 400 | Huge condensed poster words, headlines, wordmark. Uppercase, leading 0.9, tracking -0.01em. Crop at edges freely. |
| Body / UI | **Space Grotesk** | 400, 500, 700 | Captions, web body, buttons, card titles. Techy but readable. |
| Mono / labels | **Space Mono** | 400, 700 | Eyebrows, timestamps `09:00 WIB`, barcodes' numeric strings, small print, tokens/data. Uppercase, tracking +0.08em. |

Scale (web, px): 12 label / 14 small / 16 body / 20 subhead / 32 section /
56 H1 / 96+ hero word. Poster (1080×1350): display word ≥220px, eyebrow
28px mono, small print 20px mono.
Line-height: display 0.9, body 1.5. Body measure 60–75 chars.
Fallbacks: Anton → 'Arial Narrow', Impact; Space Grotesk → Inter, system;
Space Mono → ui-monospace, monospace. `font-display: swap` always.

Google Fonts import:
```css
@import url('https://fonts.googleapis.com/css2?family=Anton&family=Space+Grotesk:wght@400;500;700&family=Space+Mono:wght@400;700&display=swap');
```

## 5. Spacing & grid

- 4px base unit. Scale: 4, 8, 12, 16, 24, 32, 48, 64, 96.
- Web container max 1200px, 24px gutters mobile / 48px desktop.
  Breakpoints 375 / 768 / 1024 / 1440. Mobile-first, no horizontal scroll
  (poster words may crop inside their own overflow-hidden block only).
- Corners: **0px radius everywhere.** Sharp is the brand. (Avatar circle
  imposed by Instagram is the only exception.)
- Borders 2px ink; section dividers 2px ink or a full acid band.
- Shadows: hard offset only — `6px 6px 0 var(--ink)` on cards/buttons.
  No blur shadows, no glassmorphism, no gradients (flat fields only).

## 6. Components

- **Button primary:** acid bg, ink text, Anton uppercase 16px, padding
  14px 24px, 2px ink border, hard shadow 4px; hover translate(-2px,-2px)
  shadow 6px; active translate(2px,2px) shadow 0. Min target 44px.
- **Button secondary:** paper bg, same geometry. **Ghost:** ink text,
  underline offset 4px, mono label style.
- **Card:** paper bg, 2px ink border, hard shadow 6px, eyebrow mono label
  top-left, Anton title, Space Grotesk body. Acid header band optional.
- **Tag/chip:** mono 12px uppercase, 2px ink border, acid or paper fill,
  square. Status colors: signal = alert, electric = info, acid = go.
- **Input:** paper bg, 2px ink border, Space Grotesk 16px (prevents iOS
  zoom), label mono above, focus = 3px electric outline offset 2px.
- **Barcode strip:** repeating ink bars (CSS gradient or SVG), mono digits
  under it. Decorative; aria-hidden.

### IG poster template (1080×1350, 4:5)

1. Split field: acid top 45–55%, paper bottom. Hard horizontal seam.
2. Display word (Anton) across the seam or top, ≥220px, may crop L/R.
3. One central figure/object (Blender render) crossing the seam.
4. Scattered oversized glyphs (+ < > : letters) in paper zone, ink, ≤6.
5. Glitch pixel dissolve on the figure, magenta/cyan/signal/electric,
   denser at edges, ≤5% coverage.
6. Eyebrow mono top-left uses the topic's own invented terms, e.g.
   `SHELL PROTOCOL — RS-001A / DAY NNN / 09:00` (or 18:00).
   **Posters are NOT branded malsookism** — no `MALSOOKISM` wordmark or
   `M//` mark on the poster. Each topic invents its own fictional brand
   terms: series name, codename, mark, eyebrow, hook line, footer credits
   and hashtags (e.g. Marathon study → VELD//9; ramen rain → Rain Service /
   STEAM OVER STATIC). The malsookism identity lives in the account,
   caption and this system — not on the poster face.
7. Small print mono bottom corners: left = concept credit/inspiration,
   right = `PROCEDURAL BLENDER — ORIGINAL STUDY`.
8. Safe margin 64px for text; figure/word may bleed. Check thumbnail at
   10% size: word + figure + acid must read instantly.

## 7. Motion & glitch motif

- Motion tokens: 120ms snap (hover/press), 240ms standard, 400ms entrance.
  Easing `cubic-bezier(.2,.9,.2,1)`; entrances may overshoot slightly.
  Transform/opacity only. Respect `prefers-reduced-motion`: no glitch
  animation, instant state changes.
- Glitch: RGB-split slices (signal/electric offsets ±3px), pixel blocks
  4–12px, max 2 bursts per view, ≤300ms each. Glitch = signal decay,
  use on hover of display words and poster figures — never on body text,
  never flashing >3×/sec.
- Stagger lists 40ms/item, max 8 items.

## 8. Voice & caption style

- Hook line first, ALL CAPS, ≤6 words, period. e.g. `DISPOSABLE BODY.
  PERMANENT SIGNAL.`
- Then 2–3 lines: what the concept is, what design language it studies,
  one honest process note (procedural Blender / tool used).
- Credit inspiration, state originality: "Original concept study, not
  official <X> art." when riffing on a game/brand.
- Hashtags 3–5, last line: `#Blender3D #B3D #GameDesign #ConceptArt`
  + one topic tag. No hashtag walls, no emoji spam (≤1 emoji, acid square
  🟢 is the house emoji).
- Day counter in every caption: `Day NNN — 09:00 drop.` Builds the streak.
- Voice: terse, confident, zero corporate-speak. Fragments OK. No
  "excited to announce", no engagement bait ("comment X to win").

## 9. Do / Don't

**Do:** huge type, flat acid fields, hard shadows, square corners, mono
labels, one hot accent, crop words, show process, keep the streak.
**Don't:** gradients, blur/glass, rounded pill UI, beige minimalism,
purple-neon gaming cliché, copying key art/logos, paid fonts, emoji icons
(use SVG/text glyphs), posting without Ollie's approval of the exact
render + caption.

## 10. Workflow hookup

- Concepts: Ollie gives concept of the day → render/design → show render +
  caption → approve → post/schedule 09:00 & 18:00 WIB.
- Tools: ui-ux-pro-max skill for style/color/type decisions, Font MCP
  advisory for typography (free fonts only, hunting disabled), Blender MCP
  for renders, Penpot MCP for editable canvas layout + SVG/PDF/PNG export
  (Figma MCP writing needs a paid seat, so Penpot is the free route),
  Instagram + Threads connectors to post. See `docs/WORKFLOW.md`.
- Tokens: `tokens.css` / `tokens.json` beside this file are source of truth
  for values; update them here first, then everywhere else.
