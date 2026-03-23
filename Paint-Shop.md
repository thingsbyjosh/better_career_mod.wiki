# Paint Shop

## Overview

The Paint Shop lets you customize your vehicle's appearance. Paint options are gated by your garage's tier — higher tiers unlock more colors, per-part painting, and custom finishes.

## Tier System

| Tier | Colors | Per-Part Painting | Finishes | Slot Price |
|------|--------|-------------------|----------|------------|
| T0 | 16 curated colors | No | Fixed low-gloss | $250 |
| T1 | 16 curated colors | Yes ($50/part) | Fixed low-gloss | $250 |
| T2 | Full RGB picker | Yes ($50/part) | All finishes | Varies by finish |

## T0/T1 Color Palette (16 Colors)

| Color | Preview |
|-------|---------|
| Arctic White | Light white |
| Bone | Off-white/cream |
| Silver | Medium gray |
| Anthracite | Dark gray |
| Pitch Black | Near-black |
| Candy Red | Bright red |
| Brick Red | Dark red |
| Navy Blue | Dark blue |
| Cobalt Blue | Bright blue |
| Forest Green | Dark green |
| Olive Drab | Yellow-green |
| Sunflower Yellow | Bright yellow |
| Pumpkin Orange | Deep orange |
| Grape Purple | Deep purple |
| Hot Pink | Bright pink |
| Brown | Dark brown |

All T0/T1 colors use a fixed low-gloss finish (no metallic, low clearcoat).

## T2 Paint Finishes

| Finish | Price | Description |
|--------|-------|-------------|
| Factory | $600 | Standard factory paint |
| Semi-Gloss | $1,000 | Subtle shine |
| Gloss | $1,500 | Full glossy finish |
| Semi-Metallic | $1,500 | Light metallic flake |
| Metallic | $2,500 | Full metallic |
| Matte | $1,800 | Flat, non-reflective |
| Chrome | $3,400 | Mirror-like chrome |

T2 garages also unlock the full RGB color picker (0-255 per channel) and PBR sliders for metallic, roughness, clearcoat, and clearcoat roughness.

## Per-Part Painting (T1+)

At Tier 1 and above, you can paint individual body parts separately:
- Parts are grouped by category: Body, Bumpers, Doors, Hood & Trunk, Fenders, Mirrors & Trim, Lights, Other
- Each part can have a different color from the 3 global paint slots
- Per-part custom paint costs **$50 per part** on top of slot pricing

## How It Works

1. Open the paint interface from your garage
2. **Select a paint slot** (3 global slots via tabs at the top)
3. **Choose a color** — palette grid (T0/T1) or RGB sliders (T2)
4. **Choose a finish** — T2 only; T0/T1 shows locked finish options with a lock icon
5. **Per-part painting** — T1/T2: expand part groups, select individual parts to customize
6. **Live preview** — All changes preview instantly on your vehicle
7. **Apply** — Confirm and pay; the vehicle is repainted and saved

## Cost Calculation

You only pay for what you change:

```
Total = (changed slots x slot price) + (changed parts x $50)
```

- If you change 1 slot at T0: $250
- If you change 1 slot at T2 with Metallic finish + 3 parts: $2,500 + $150 = $2,650
- No charge if you exit without changes

## Persistence

- Paint is saved to your vehicle's config and part conditions
- Survives garage transfers, save/load, and session restarts
- Reverting (closing without applying) restores the previous paint state
