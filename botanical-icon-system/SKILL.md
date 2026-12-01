---
name: botanical-icon-system
description: Design, extend, and export engraved botanical product icons for the Kohl Design studio herbarium. Use whenever creating an app icon, favicon, or brand mark for a new Kohl product, adding a new plant specimen to kohl-design's Herbarium, or generating a complete /public icon bundle (icon.svg, PNGs, apple-touch-icon, favicon).
---

# Botanical Icon System (Kohl Studio Herbarium)

This skill codifies the visual spec and workflow for creating cohesive engraved botanical product icons across Henrik's studio (`kohl.design` and all side products).

## Core Principle: One Herbarium, Distinct Silhouettes

Instead of recoloring the same `BrandFlower` for every product, `kohl.design` owns a **Botanical Specimen Family**:
- `BrandFlower` (Chrysanthemum) is reserved for `kohl.design` as the parent studio mark. **Never redraw, trace over, or simplify the original `BrandFlower` geometry**—always use its canonical SVG paths untouched.
- Each sibling product claims its own distinct botanical specimen drawn in the same calm, engraved editorial craft.
- **Single Engraved Mark Everywhere**: Use the same engraved botanical drawing across all sizes (`512px`, `192px`, `180px`, `32px`, `16px`). Do **not** create heavy solid-filled "micro" silhouette variants—keep the airy linework consistent everywhere.

## Canonical Icon Spec

Every product icon MUST adhere to these exact geometric and token rules:

1. **Canvas & Squircle**:
   - ViewBox: `0 0 512 512`, `width="512" height="512"`.
   - Web/SVG squircle: `<rect width="512" height="512" rx="112" fill="BG" />`.
   - `apple-touch-icon.png` (`180×180`): Full bleed (`rx="0"`), since iOS applies its own squircle mask.
2. **Optical Safe Area**:
   - Keep artwork centered within `x: 96..416`, `y: 88..424` (~65%–70% of the tile) so marks breathe inside both squircle and circular masks.
3. **Linework Weights (512px space)**:
   - Primary stem / outer contour: `stroke-width="9"` to `"10"`, `stroke-linecap="round"`, `stroke-linejoin="round"`, `fill="none"`.
   - Secondary internal veins / ribs: `stroke-width="4.5"` to `"5.5"`, `opacity="0.65"`–`"0.72"`.
   - Keep total path count restrained (8–15 clean Bezier paths)—engraved and editorial, never cluttered clipart.
4. **Token-Locked Color Palettes**:
   Use only approved high-contrast pairs from `kohl-design`:
   - **Pine & Cream**: `#005243` bg / `#F2F7F5` fg (`pine-600` / `pine-50`)
   - **Deep Pine & Blush**: `#01201A` bg / `#FCD3D6` fg (`pine-800` / `crimson-100`)
   - **Blush & Deep Crimson**: `#FCD3D6` bg / `#420009` fg (`crimson-100` / `crimson-800`)
   - **Deep Crimson & Blush**: `#420009` bg / `#FCD3D6` fg (`crimson-800` / `crimson-100`)
   - **Cream & Deep Pine**: `#F2F7F5` bg / `#01201A` fg (`pine-50` / `pine-800`) + subtle `rgba(1,32,26,0.14)` 8px inset border
   - **Deep Pine & Mint**: `#01201A` bg / `#A8DFD1` fg (`pine-800` / `pine-100`)
   - *Companion earth tones (when needed for extra distinction)*:
     - **Deep Pine & Ochre**: `#01201A` bg / `#E9C87B` fg
     - **Deep Slate & Mist**: `#1B2E36` bg / `#D8E7EC` fg

## Existing Herbarium Registry (`kohl-design`)

Before drawing a new specimen, check `kohl-design/components/botanicals/herbarium.ts` (and preview live at `/design-system/icon-studio`):
- **Claimed**:
  - `chrysanthemum` — `kohl.design` (Pine & Cream — original `BrandFlower`)
  - `olive-sprig` — `Köhlisar` (Deep Pine & Blush)
  - `night-poppy` — `Kohlala` (Blush & Deep Crimson)
  - `quill-leaf` — `Kohl Quotes` (Deep Crimson & Blush)
  - `ginkgo-fan` — `kohl-canvas` (Cream & Deep Pine)
- **Ready to claim**: `fig-leaf`, `fern-frond`, `oak-acorn`, `pine-cone`, `clover`.

## Workflow: Adding a Product Icon

### Step 1: Claim or Author a Specimen
- If an unclaimed specimen in `kohl-design/components/botanicals/herbarium.ts` fits the product's theme, set its `assignedTo` field to the product name.
- Otherwise, add a new `BotanicalSpecimen` entry to `HERBARIUM` with `svg(fg)` following the Canonical Icon Spec above.

### Step 2: Generate the Product's `/public` Asset Pack
Every Next.js / web product should receive:
- `public/icon.svg` — Engraved specimen with `rx="112"` squircle.
- `public/icon-512.png` — 512×512 PNG from `icon.svg`.
- `public/icon-192.png` — 192×192 PNG from `icon.svg`.
- `public/apple-touch-icon.png` — 180×180 PNG from **full-bleed** (`rx="0"`) engraved specimen.
- `public/favicon-32.png` (and/or `public/favicon.ico`) — 32×32 from `icon.svg`.

You can export all five files in one click from `/design-system/icon-studio`, or render them programmatically via `sharp` / `rsvg-convert` using `buildProductIconSvg()` from `kohl-design/components/botanicals/herbarium.ts`.

### Step 3: Wire Metadata in Next.js (`app/layout.tsx`)
Point `metadata.icons` at the generated assets:

```ts
export const metadata: Metadata = {
  icons: {
    icon: [
      { url: "/icon.svg", type: "image/svg+xml" },
      { url: "/favicon-32.png", sizes: "32x32", type: "image/png" },
    ],
    apple: [{ url: "/apple-touch-icon.png", sizes: "180x180", type: "image/png" }],
  },
};
```

### Step 4: Verify
- Visually inspect the icon at `64px` and `16px` on light and dark backgrounds.
- Run `npm run build` in `kohl-design` if `herbarium.ts` was updated.
