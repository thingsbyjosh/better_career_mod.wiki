# Weather

## Weather States

| State | Duration (real time) | Traffic Speed |
|-------|---------------------|---------------|
| Sunny | 15-40 min | 1.0x (normal) |
| Overcast | 5-15 min | Slightly reduced |
| Drizzle | 3-10 min | Reduced |
| Storm | 2-3 min | Significantly reduced |
| Snow | 5-10 min | Reduced |
| Blizzard | 1.5-2.5 min | 0.4x (minimum) |

Storms and blizzards are intense but brief.

## Seasonal Probabilities

Weather probabilities are based on **real calendar months** (January through December):
- **Summer months** — Mostly sunny with occasional storms
- **Winter months** (Dec-Feb) — Snow and blizzard possible (5% blizzard chance)
- **Spring/Autumn** — Mix of sun, overcast, and drizzle

## Transitions

Weather changes use **180-second (3-minute) smooth transitions** between states. You'll see gradual changes in:
- Cloud density
- Rain/snow intensity
- Fog levels
- Wind strength
- Ambient sounds

## Gameplay Effects

- **Road surface** — Ground model changes: DRY (< 400 rain drops) → WET → STORM (> 1500 drops)
- **Traffic speed** — AI traffic multiplier goes from 1.0 (sunny) down to 0.4 (blizzard)
- **Visibility** — Fog and precipitation reduce sight distance
- **Wind** — Affects vehicle stability at high speeds
- **Thunder/Lightning** — 40-120 second intervals, 0.08 second flash duration

## Settings

- Toggle weather on/off
- Lock to a specific season (overrides real calendar)
- Weather regenerates each session based on the current month
