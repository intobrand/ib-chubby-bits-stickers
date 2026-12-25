---
name: ib-chubby-bits-stickers
description: Create and extend pure-vector static and animated stickers in the Chubby Bits Stickers visual system. Use for original kawaii everyday foods, produce, and cozy lifestyle and seasonal holiday objects featuring warm-white die-cut borders, organic hand-inked charcoal outlines with intentional micro-breaks, same-hue soft shading, minimal deadpan expressions, and grounded restrained micro-motion (<= 1.6% scale breath, <= 1.8 deg tilt).
---

# Chubby Bits Stickers (`ib-chubby-bits-stickers` · v1.1.0)

A commercial pure-vector sticker style system depicting original everyday foods, produce, pastries, and cozy household objects. Every sticker uses a fixed multi-color vector palette (does not support `currentColor` recoloring) and is built for instant legibility at 128 px chat-bubble scale on both light (`#FFFFFF`) and dark (`#1E1C1A`) messaging backgrounds.

## 1. Visual DNA & Craft Laws

1. **Subject Domain**: 100% original everyday foods, produce, drinks, pastries, and cozy lifestyle and seasonal holiday objects. No animal characters.
2. **Dark-Mode Die-Cut Border (Strategy A)**: Wrap the entire silhouette in a smooth warm-white die-cut margin (`#FFFFFF`) so the sticker reads cleanly on both light and dark chat backgrounds without glowing artifacts.
3. **Pure Vector Discipline (`512x512` SVG)**:
   - Strict `viewBox="0 0 512 512"` with `>= 14%` safe margin (`safe_box: [68, 68, 444, 444]`).
   - Fixed multi-color palette fills and contours (no `currentColor` recoloring).
   - Zero `<filter>` tags, zero `<image>` tags, zero `fill-rule="evenodd"` attributes.
4. **Hand-Inked Outline & Corner Craft**:
   - Use warm charcoal ink (`#262321`) with organic tapered contours.
   - Split outline paths at corners exceeding `28 deg` and cap every line break, limb end, and facial stroke with 10-segment 100% convex tangent-normal round caps.
   - Include subtle intentional line breaks (`3.5% - 5.0%` of perimeter) for hand-drawn warmth.
5. **Same-Hue Soft Shading**: Keep interior shadow tones within `delta_L <= 9.0%` of the base fill hue to maintain plush softness without muddy contrast.
6. **Inanimate Face Integration & Proportions**:
   - Place minimal faces directly on the object's natural surface — never add artificial circular or oval face patches.
   - Keep the facial cluster (eyes + mouth/blush) within `26% - 38%` of body width.
   - Rotate across calm, expressive archetypes: short bar (`• ▬ •`), three-dot (`• ● •`), no-mouth dots (`•   •`), sleepy closed (`︶ • ︶`), and rare tiny smiles (`<= 6%` of a pack).
7. **Stubby Limbs & Clean Silhouettes**:
   - Apply rounded stubby limbs (`15 - 18 px`) to roughly `30%` of a series for silhouette rhythm.
   - Keep subjects clean and standalone; avoid floating sparkles or clutter unless narratively essential (e.g., `Zzz` on `01-sleepy-croissant.svg`).

## 2. Palette Tokens

| Token | Hex | Role |
|---|---|---|
| `charcoal_ink` | `#262321` | Primary hand-inked contours & eyes |
| `die_cut_white` | `#FFFFFF` | Outer die-cut sticker border |
| `warm_cream` | `#FDFBF6` | Highlights, pastry dough, pillow base |
| `butter_yellow` | `#FCE397` | Pastries, lemons, warm accents |
| `warm_kraft` | `#D9A875` | Baked crusts, teapot, cozy wood/paper |
| `peach_blush` | `#FAD6CC` | Soft pastel bodies & warm highlights |
| `peach_shade` | `#F1BCB0` | Same-hue soft underside shading |
| `coral_tomato` | `#EC6F5E` | Berries, tomatoes, warm focal accents |
| `cheek_pink` | `#F6B4C6` | Subtle rosy cheek dots |
| `sage_green` | `#9FC088` | Leaves, sprouts, matcha accents |
| `sky_pastel` | `#BCD8F2` | Cool cozy accents & fabrics |
| `lavender_mist` | `#CFC1E5` | Soft pastel secondary accents |

## 3. Semantic SVG Layer Contract

Organize every `512x512` SVG with standardized `<g>` IDs so static assets animate cleanly without redrawing:

- `#fx` — rare narrative floating accents (kept empty on standalone objects)
- `#main` — root subject group containing:
  - `#limbs` — stubby arms/feet (when present)
  - `#ears` — top tabs/ears/handles (when present)
  - `#body` — primary silhouette, interior fills, same-hue shading, and inked outlines
  - `#hat` — toppers, leaves, lids, cream caps
  - `#face-a` — eyes, mouth, and cheek blush (damped `0.35x` during line-boil to stay crisp)
  - `#props` — ribbons, stems, spoons, and surface accents

## 4. Restrained Micro-Motion & Export Compliance

- **Canvas & Timing**: `320x320 px` transparent RGBA, `12 frames @ 10 fps` (`1.2 s` seamless loop).
- **Motion Presets**:
  - `cozy_breath` — gentle planted-base breathing (`<= 1.6%` scale)
  - `gentle_tilt` — subtle pivot rock (`<= 1.8 deg`)
  - `grounded_sway` — soft weighted lateral sway
- **Line-Boil**: `0.65 px` stepped vertex boil with `0.35x` dampening on `#face-a`.
- **Platform Size-Limit Compatibility**:
  - Motion budget (`avg_frame_diff_pct`): `0.5% - 4.0%`
  - Safe margin (`min_margin_px`): `>= 8 px`
  - Animated WebP (`loop=0`), Animated GIF (254-color shared palette + transparent background), and APNG meeting common messaging platform file-size limits (`<= 300 KB` APNG for LINE compatibility; `<= 500 KB` WebP/GIF/APNG for iMessage compatibility).

## 5. Reference Anchors

Inspect the 8 included pure-vector SVGs in `anchors/` before creating new stickers to match contour weight, line-break cadence, shading depth, and facial scale:

- `anchors/01-sleepy-croissant.svg`
- `anchors/03-boba-milk-tea.svg`
- `anchors/05-strawberry-shortcake.svg`
- `anchors/07-chubby-radish.svg`
- `anchors/10-cloud-pillow.svg`
- `anchors/16-plump-strawberry.svg`
- `anchors/21-warm-teapot.svg`
- `anchors/39-cozy-taiyaki.svg`
