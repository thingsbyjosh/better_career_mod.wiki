# Pricing Engine

## How Vehicle Values Are Calculated

BCM uses a deterministic pricing engine that considers multiple factors.

## Base Depreciation

An **S-curve depreciation** model:
- New vehicles lose value quickly in the first years
- Mid-life vehicles depreciate steadily
- Very old vehicles bottom out
- **Classic exception**: Pre-1990 sports cars can appreciate over time

## Factors

| Factor | Effect |
|--------|--------|
| Vehicle class | Luxury cars hold value differently than economy |
| Age | S-curve depreciation |
| Mileage | Higher mileage reduces value |
| Condition | Excellent to Poor multiplier |
| Market dispersion | Class-based price variance |
| Liquidity | How quickly the class sells |

## Modifiers

Additional price adjustments:
- **Weekend bonus** — Slightly higher prices on weekends
- **Single owner** — Premium for fewer previous owners
- **Suspicious mileage** — Discount for abnormally low mileage on old vehicles
- **Psychological rounding** — Prices rounded to natural-looking numbers

## Price Range

- Minimum: ~$1,500
- Maximum: ~$1,500,000
- Markup applied on top for seller profit margin
