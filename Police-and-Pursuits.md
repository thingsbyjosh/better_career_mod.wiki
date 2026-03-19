# Police & Pursuits

## Overview

BCM features a 3-level pursuit system with damage-based and time-based escalation, interceptors, spike strips, and persistent consequences.

## Pursuit Levels

| Level | Aggression | Features |
|-------|-----------|----------|
| 1 | 0.40 | Basic chase, standard units |
| 2 | 0.65 | More aggressive, coordinated response |
| 3 | 1.00 | Maximum aggression, interceptors, spike strips |

### Escalation

Pursuits escalate through two mechanisms:
- **Damage-based**: Accumulating damage costs during pursuit raises the level
- **Time-based**: After **3 minutes** at the same level without damage escalation, auto-escalates one level

## How Pursuits Start

- **Speed cameras** — Automated fines and alerts
- **Mobile radar spots** — Rotating positions around the map
- **No license plate** — Driving without plates triggers detection
- **Citizen reports** — Witnesses report reckless driving
- **Vehicle recognition** — Previously flagged vehicles trigger re-engagement (based on heat level)

## Interceptors

At Level 3:
- Up to **2 interceptors** active simultaneously
- Spawn **300-500 meters** ahead of the player
- Maximum aggression (1.0)
- Spawn every **35 seconds** if below max count
- Pass distance: 80 meters

## Spike Strips

At Level 3:
- Up to **2 spike strips** deployed per roadblock
- Positioned 4 meters ahead of roadblock location
- Multiple configurations available

## Ending a Pursuit

### Evading
- Get far enough away from all pursuing units
- Stay hidden long enough for pursuit to expire

### Getting Busted
- Come to a complete stop or crash
- Fines applied based on accumulated offenses
- Heat points added

## Police Settings

| Setting | Options | Default |
|---------|---------|---------|
| Police Enabled | On/Off | On |
| Police Count | 1-12 | 3 |
| Spawn Mode | Flexible/Static | Flexible |
| Flexible Min | 1-3 | 1 |
| Flexible Max | 2-6 | 4 |
| Additive | On/Off | Off |
| Pursuit HUD | On/Off | On |

Police is completely deactivated during the tutorial.
