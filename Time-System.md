# Time System

## Calendar

BCM uses a **real 365-day calendar** with leap year support. Seasons follow the real months:

| Season | Months |
|--------|--------|
| Spring | March - May |
| Summer | June - August |
| Autumn | September - November |
| Winter | December - February |

Career starts on **March 15, 2026** at 5:00 PM.

## Day/Night Cycle

At base (1x) speed:
- 1 real minute = 15 game minutes
- 1 game day = ~96 real minutes
- Night (6 PM to 7 AM) lasts ~10 real minutes
- Day lasts ~38 real minutes

### Time Speed Presets

| Preset | Multiplier |
|--------|-----------|
| Very Slow | 0.25x |
| Slow | 0.5x |
| Normal | 1.0x |
| Fast | 2.0x |

Speed is clamped at a maximum of 8.0x.

### Night Duration Presets

| Preset | Night Ratio |
|--------|------------|
| Realistic | 1.0 (same as day) |
| Slow | 0.5 |
| Normal | 0.208 |
| Fast | 0.1 |
| Very Fast | 0.024 |

### Skip Nights

When enabled, nighttime runs at **100x speed**, effectively fast-forwarding to morning.

## Sleep

- Sleep at your home garage to advance time
- Minimum sleep: **1 game hour**
- Maximum sleep: **24 game hours**
- Sleeping triggers pending loan payments on completion
- Handles midnight crossing correctly

## Real Time vs Game Time

The system tracks both:
- **Game time** — Used for calendar, weather, day/night, loan due dates
- **Real time** — Used for time-based calculations and decay
