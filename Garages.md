# Garages

## Overview

Garages are your vehicle storage locations. You start with one empty garage and can purchase more across the map.

## Garage Tiers

| Tier | Name | Features | Upgrade Cost |
|------|------|----------|-------------|
| T0 | Basic | Storage, 16-color palette, 3 slot painting | — |
| T1 | Paint Booth | + Per-part painting, expanded paint options | $10,000 |
| T2 | Pro Shop | + Full RGB colors, all finishes, virtual dyno | $50,000 |

## Capacity

- Each garage has a **base capacity** (number of vehicle slots) defined by location
- You can purchase additional capacity slots — cost scales exponentially
- Free slots = current capacity minus parked vehicles

## Virtual Dyno (T2)

Tier 2 garages unlock a virtual dyno for performance testing:

- Measures peak torque and power from your vehicle's engine data
- Calculates a **performance class** (S / A / B / C / D)
- Torque curve sampled every 50 RPM and displayed as an interactive chart
- Up to **20 runs saved per vehicle** in the dyno history
- Access via the Dyno window on the XP Desktop

## Paint Booth

Paint features are integrated into the garage tier system — see [Paint Shop](Paint-Shop) for full details.

| Tier | Paint Feature |
|------|--------------|
| T0 | 16-color palette, 3 global paint slots ($250/slot) |
| T1 | + Per-part painting ($50/part) |
| T2 | + Full RGB picker, all finishes ($600-$3,400/slot) |

## Vehicle Transfer

Move vehicles between garages:

- **Cost**: $500 per transfer
- **Travel time**: Based on distance between garages
  - 100m distance: ~1 minute
  - 3,000m distance: ~20 minutes
  - Linear interpolation between min and max
- Vehicle is marked as "transferring" and unavailable during transit
- Transfer status checked every 30 seconds

## Home Garage

- Your first purchased garage becomes the starter/home garage
- This is where you spawn by default
- Vehicles track their current garage location

## Managing Garages

- **Phone App**: Garage Manager for browsing vehicles, checking capacity, and initiating transfers
- **Browser**: Belasco Realty for purchasing new properties

## Garage Locations

### West Coast USA
Multiple garages available across the map including urban, suburban, and rural locations.

### Italy
Limited garage selection available.
