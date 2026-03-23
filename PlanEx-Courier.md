# PlanEx Courier System

## Overview

PlanEx is a multi-stop courier dispatch system. You pick up packs from a depot, deliver to multiple stops along a route, and return to the depot.

## How It Works

1. **Browse available packs** at the PlanEx dispatch site or phone app
2. **Accept a pack** (must meet level requirements)
3. **Select a loaner vehicle** or use your own
4. **Drive to depot** — Navigate to the designated pickup point
5. **Pick up cargo** — Load and confirm
6. **Deliver to stops** — Follow GPS waypoints, deliver at each stop
7. **Return to depot** — Complete the circuit and drop off pickups
8. **Collect payment** — Based on distance, cargo, performance, and reputation

## Operating Hours

PlanEx dispatch operates between **06:00 and 22:00** game time. Outside these hours a "Closed" banner appears on both the computer and phone UIs, and you cannot accept new packs.

## Driver Levels

PlanEx has a **20-level progression system** with bilingual rank titles:

| Level | EN Title | ES Title |
|-------|----------|----------|
| 1 | Rookie | Novato |
| 2 | Courier | Mensajero |
| 3 | Delivery Driver | Repartidor |
| 4 | Hauler | Transportista |
| 5 | Operator | Operador |
| 6 | Specialist | Especialista |
| 7 | Professional | Profesional |
| 8 | Coordinator | Coordinador |
| 9 | Supervisor | Supervisor |
| 10 | Expert | Experto |
| 11 | Captain | Capitan |
| 12 | Master | Maestro |
| 13 | Strategist | Estratega |
| 14 | Director | Director |
| 15 | Tycoon | Magnate |
| 16 | Architect | Arquitecto |
| 17 | Titan | Titan |
| 18 | Legend | Leyenda |
| 19 | Grandmaster | Maestro Supremo |
| 20 | Logistics Legend | Leyenda de la Logistica |

Levels are grouped into **5 tiers** (4 levels each):
- Tier 1: Levels 1-4
- Tier 2: Levels 5-8
- Tier 3: Levels 9-12
- Tier 4: Levels 13-16
- Tier 5: Levels 17-20

Higher tiers unlock better packs and larger loaner vehicles.

## Organization Reputation

PlanEx has its own organization with reputation levels that unlock loaner vehicles:

| Rep Level | Title | Loaner Access |
|-----------|-------|--------------|
| -1 | Temp Worker | Pigeon, Miramar |
| 0 | Casual | + Lansdale |
| 1 | Regular | + H-Series Van |
| 2 | Veteran | + MD Series |
| 3 | Master | + DT40L Semi |

## Loaner Vehicles

| Tier | Vehicle | Capacity | Daily Cost | Rep Required |
|------|---------|----------|-----------|--------------|
| 1 | Pigeon | 168 slots | $350 | Temp Worker (-1) |
| 2 | Miramar | 128 slots | $750 | Temp Worker (-1) |
| 3 | Lansdale | 96 slots | $1,000 | Casual (0) |
| 4 | H-Series | 256 slots | $4,300 | Regular (1) |
| 5 | MD Series | 768 slots | $17,700 | Veteran (2) |
| 6 | DT40L | 1,280 slots | $34,000 | Master (3) |

- Daily cost is charged once per day per tier used (all-or-nothing, not per hour)
- Loaner damage is assessed on despawn and deducted from earnings
- After completing a pack, the loaner has a **4-minute idle timeout** before auto-despawn
  - Warning toast at 60 seconds remaining
  - Accept another pack to keep the loaner active

## Fatigue System

Earnings decrease as you complete more packs in a single game day:

| Pack # Today | Earnings Multiplier |
|-------------|-------------------|
| 1st | 100% |
| 2nd | 100% |
| 3rd | 85% (-15%) |
| 4th+ | 70% (-30%) |

Fatigue resets each game day and does **not** affect XP — only earnings.

## Payment

### Earnings Calculation

```
finalPay = basePay x reputationMultiplier x fatigueMultiplier x starMultiplier
```

- **Reputation multiplier**: 1.0x at level 1, scaling up to 1.6x at level 20
- **Star multiplier**:

| Stars | Pay Modifier |
|-------|-------------|
| 1 | 50% |
| 2 | 70% |
| 3 | 90% |
| 4 | 100% |
| 5 | 110% |

### Deductions

The following are subtracted from your gross pay:
- Loaner daily rental fee (if you used a loaner that day)
- Loaner repair costs (based on damage percentage)

## XP & Star Rating

### XP Modifiers

| Stars | XP Modifier |
|-------|------------|
| 1 star | -30% |
| 2 stars | -15% |
| 3 stars | Base (0%) |
| 4 stars | +10% |
| 5 stars | +15% |

### Streak Bonus

Completing consecutive packs without a break builds a streak:
- 5% bonus XP per streak level, capped at 25%
- Only applies to positive star XP (3+ stars)

### Star Rating Factors

Your star rating is based on a weighted score:

| Factor | Weight | Description |
|--------|--------|-------------|
| Damage | 30% | Cargo and vehicle damage |
| Precision | 25% | On-time delivery, no infractions |
| Time | 20% | Route completion vs estimate |
| G-Force | 15% | Smooth driving (low lateral G) |
| Police | 10% | No police interactions |

| Score | Stars |
|-------|-------|
| 90+ | 5 stars |
| 75-89 | 4 stars |
| 50-74 | 3 stars |
| 25-49 | 2 stars |
| <25 | 1 star |

## Cargo Load Slider

Before accepting a pack, you can adjust the **cargo load percentage** (10-100%, default 50%):
- Scales the estimated pay, weight, and slot count displayed
- Phone offers quick presets: 20%, 50%, 70%, 100%
- A heavy load warning appears when the slider exceeds your loaner's recommended threshold (typically 60%)

## Special Routes

Special premium routes offer themed deliveries with unique flavor text:

| Category | Icon | Description |
|----------|------|-------------|
| Medical | Hospital | Medical delivery |
| VIP | Star | Priority/VIP transport |
| Industrial | Factory | Industrial cargo |
| Humor | Party | Fun/special delivery |
| Police | Shield | Law enforcement cargo |
| Cultural | Theater | Cultural event delivery |

- Each special route has a **route code** (format: PNX-XXXX)
- Special routes offer higher payouts and unique bilingual descriptions
- They appear in the regular pack pool mixed with normal routes

## Route Organizer

Once on a route, you can manage your stop order:

### Drag Reorder (Phone)
- On the Route tab, drag stops to change delivery order
- Available during active route or returning state

### Pin Stops
- Pin a stop to a fixed position in the route
- Pinned stops are protected from optimization

### Route Optimization
- Tap "Optimize" to run a nearest-neighbor algorithm
- Calculates the shortest path from your current position
- Respects pinned stop positions

### Pre-Accept Reorder (Computer)
- On the pack detail page, reorder stops before accepting
- Your custom order is preserved when the route starts

## Returning to Depot

After delivering all stops:
1. Route enters **"Returning"** state
2. A banner shows on the phone Route tab: "Returning to [depot name]"
3. Drive back to the depot to complete the route
4. If you picked up items, you must drop them off at the depot
5. Results screen shows earnings, XP, and star rating

## Pack Mechanics

Packs can have special mechanics shown as colored badges:

| Mechanic | Color | Effect |
|----------|-------|--------|
| Urgent | Red | Time-pressure delivery |
| Fragile | Orange | Cargo damage penalty |
| Temperature | Blue | Cold-chain (timed expiry per stop) |
| Speed Limit | Orange | Zone speed enforcement |
| Capacity | Gray | Exact container size required |

## Pack Generation

- Pool rotates every **6 game hours** (1/4 of a game day)
- Seed-based deterministic generation for consistent routes per rotation
- Tag-based coherence: sender and receiver types match (e.g., warehouse to shop)
- Tier weights: lower tiers appear more frequently, with proximity boost near player's tier
- Level-locked packs show with a "LVL X+" overlay

## Accessing PlanEx

- **Phone**: PlanEx App
- **Browser**: `planex.com` in the XP Desktop browser
