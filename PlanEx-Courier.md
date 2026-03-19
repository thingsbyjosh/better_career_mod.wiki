# PlanEx Courier System

## Overview

PlanEx is a multi-stop courier dispatch system. You pick up packs from a depot, deliver to multiple stops along a route, and return to the depot.

## How It Works

1. **Browse available packs** at the PlanEx dispatch site
2. **Accept a pack** (must meet level requirements)
3. **Select a loaner vehicle** or use your own
4. **Pick up at depot** — Drive to the designated depot
5. **Confirm cargo** — Load cargo and confirm
6. **Deliver to stops** — Follow the GPS waypoints, deliver at each stop
7. **Return to depot** — Complete the circuit
8. **Collect payment** — Based on distance, cargo, and performance

## Driver Levels

PlanEx has a **20-level progression system** tied to the vanilla delivery branch:

- Levels are grouped into **5 tiers** (4 levels each):
  - Tier 1: Levels 1-4
  - Tier 2: Levels 5-8
  - Tier 3: Levels 9-12
  - Tier 4: Levels 13-16
  - Tier 5: Levels 17-20
- Higher tiers unlock better packs and larger loaner vehicles
- XP earned per delivery with performance stars affecting gains

### XP Modifiers

| Stars | XP Modifier |
|-------|------------|
| 1 star | -30% |
| 2 stars | -15% |
| 3 stars | Base (0%) |
| 4 stars | +10% |
| 5 stars | +15% |

Damage penalties: Low damage = 50% XP reduction, High damage = 75% XP reduction.

## Organization Reputation

PlanEx has its own organization with reputation levels:

| Rep Level | Title | Loaner Access |
|-----------|-------|--------------|
| -1 | Temp Worker | Pigeon, Miramar |
| 0 | Contractor | + Lansdale |
| 1 | Driver | + H-Series Van |
| 2 | Senior Driver | + MD Series |
| 3 | Fleet Captain | + DT40L Semi |

## Loaner Vehicles

| Tier | Vehicle | Capacity | Daily Cost |
|------|---------|----------|-----------|
| 1 | Pigeon | 168 | $350 |
| 2 | Miramar | 128 | $750 |
| 3 | Lansdale | 96 | $1,000 |
| 4 | H-Series | 256 | $4,300 |
| 5 | MD Series | 768 | $17,700 |
| 6 | DT40L | 1,280 | $34,000 |

After completing a pack, the loaner has a **4-minute idle timeout** before auto-despawn. Accept another pack to keep it.

## Payment

Payment is calculated based on:
- Distance traveled
- Cargo tier and type
- Delivery performance (stars)
- Reputation multiplier: 1.0x at level 1, scaling up to 1.6x at level 20
- Damage assessment at each stop

## Pack Generation

- Pool size scales with driver level
- Seed-based deterministic generation for consistent routes per rotation
- Tag-based coherence: sender and receiver types match (e.g., warehouse to shop)
- Minimum 5 unlocked packs guaranteed per pool
- Special routes (30-40 premium hardcoded routes) offer higher payouts

## Accessing PlanEx

- Phone PlanEx App
- PlanEx website in the browser
