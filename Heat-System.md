# Heat System

## Overview

The heat system is a persistent wanted level that affects how aggressively police respond to you.

## Heat Scale

- Accumulator range: **0 to 10,000 points**
- Display level: **0 to 10** (calculated as `floor(sqrt(accumulator / 100))`)
- Higher levels require exponentially more points

## Earning Heat

Heat points per pursuit level:

| Event | Level 1 | Level 2 | Level 3 |
|-------|---------|---------|---------|
| Level Change | 50 | 200 | 600 |
| Arrest | 30 | 120 | 400 |

## Heat Decay

Heat decays naturally using a **non-linear curve** — higher levels decay faster:
- Decay rate: **2.8 to 9.0 points/second** depending on current level
- Full decay from level 10 to 0: approximately **60 minutes**
- Decay is calculated retroactively on save load

## Vehicle Recognition

| Heat Level | Recognition Probability |
|------------|----------------------|
| 0 | 0% |
| 5 | ~50% |
| 10 | 95% |

- Recognition check every **2 seconds**
- Sight threshold: minimum 0.3
- Driving a previously flagged vehicle can trigger pursuit re-engagement

## Police Sensitivity by Heat

| Heat Level | Strictness | Suspect Frequency |
|------------|-----------|-------------------|
| 0 | 0.20 | 0.50 |
| 5 | ~0.55 | ~0.72 |
| 10 | 0.95 | 0.95 |

Score Level 1 threshold drops from 100 (low heat) to 1 (max heat), making it much easier to trigger pursuits.

## Viewing Heat

- **Heat App** on your phone shows current level
- **Police HUD** displays heat during pursuits (if enabled)
