# Police & Pursuits

## Overview

BCM features a 3-level pursuit system with damage-based escalation, interceptors, spike strips, and persistent consequences.

## Pursuit Levels

| Level | Aggression | Escalation Threshold | Features |
|-------|-----------|---------------------|----------|
| 1 | 0.40 | — | Basic chase, standard units |
| 2 | 0.65 | $20,000 damage | More aggressive, coordinated response |
| 3 | 1.00 | $80,000 damage | Maximum aggression, interceptors, spike strips |

### Escalation

Pursuits escalate through **damage-based thresholds**:
- **Level 2**: Triggered when accumulated damage costs reach **$20,000**
- **Level 3**: Triggered when damage costs reach **$80,000**

Damage costs are calculated based on:
- Police vehicle value: **$30,000**
- Civilian vehicle value: **$22,000**
- Totaled threshold: **$50,000** per vehicle
- Damage assessed every 0.5 seconds during pursuit

## How Pursuits Start

- **Speed cameras** — Automated fines and pursuit alerts
- **Mobile radar spots** — Rotating positions around the map
- **No license plate** — Driving without plates triggers line-of-sight detection by nearby police
- **Citizen reports** — Witnesses report reckless driving or speeding
- **Vehicle recognition** — Previously flagged vehicles trigger re-engagement (probability scales with heat level)

## Flexible Spawn System

In **Flexible mode** (default), police count adapts to the situation:

| State | Active Units |
|-------|-------------|
| Normal patrol (no pursuit) | Flex Min (default: 1) |
| Active pursuit | Scales up to Flex Max (default: 4) |

- Reinforcements arrive based on heat level: every 1 second (heat 10) to 8 seconds (heat 0)
- Excess units are deactivated when >250m from player — sirens off, they drive away as traffic
- In **Static mode**, a fixed police count is always active

## Interceptors

At Level 3:
- Up to **2 interceptors** active simultaneously
- Spawn **300-500 meters** ahead of the player, head-on
- Maximum aggression (1.0)
- Spawn every **35 seconds** if below max count
- Pass distance: **80 meters**

## Spike Strips

At Level 3:
- Up to **2 spike strips** deployed per roadblock
- Positioned **4 meters** ahead of roadblock location
- Multiple configurations available
- Deployed automatically at roadblock events

## Ending a Pursuit

### Evading
- Get far enough away from all pursuing units
- Stay hidden long enough for the pursuit timer to expire (30 seconds)
- The Pursuit HUD shows an evasion bar draining from full to empty

### Getting Busted
- Come to a complete stop or crash (5-second arrest timer)
- Fines applied based on accumulated offenses
- Heat points added to your permanent record
- The Pursuit HUD shows an arrest bar filling up

## Pursuit HUD

When enabled, the HUD overlay shows during active pursuits:
- Current pursuit level
- Active police count
- Arrest/evasion progress bar
- Damage cost counter
- Offense flash alerts (speeding $300, racing $600, reckless $500, etc.)
- "EVADED" or "BUSTED" result text (displayed for 4 seconds)

## Anonymous Benefactor

When you evade a pursuit with **$500+** in damage costs:
- **First evasion**: You receive a mysterious introductory SMS (no payment)
- **Subsequent evasions**: An anonymous benefactor deposits **1% of the damage cost** into your bank account
- Payment arrives via SMS with randomized bank labels

## Police Settings

| Setting | Options | Default | Notes |
|---------|---------|---------|-------|
| Police Enabled | On/Off | On | Completely disabled during tutorial |
| Spawn Mode | Flexible/Static | Flexible | |
| Police Count | 1-6 | 3 | Static mode only |
| Flexible Min | 1-3 | 1 | Active patrol units, Flexible mode only |
| Flexible Max | 2-6 | 4 | Max units during pursuit, Flexible mode only |
| Additive | On/Off | Off | On = police added on top of traffic; Off = police replace traffic slots |
| Pursuit HUD | On/Off | On | Toggle HUD overlay |

Police is completely deactivated during the tutorial.
