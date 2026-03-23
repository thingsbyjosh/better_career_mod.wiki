# Negotiation

## Overview

When you find a vehicle on the marketplace, you negotiate with the seller through the chat system. Each seller has a unique personality (archetype) that affects their negotiation style, patience, and response timing.

## Seller Archetypes

| Archetype | Firmness | Style |
|-----------|----------|-------|
| Grandmother | High | Slow, deliberate, patient but firm |
| Private Seller | Medium | Standard negotiation |
| Flipper | Medium | Experienced, knows the market |
| Dealer Pro | High | Professional, brittle under pressure |
| Enthusiast | Medium-High | Attached to the vehicle, hard to budge |
| Curbstoner | Medium | Informal, moderately flexible |
| Clueless | Low | Unsure of value, easier to sway |
| Urgent Seller | Low | Needs cash fast, responds quickly |
| Scammer | — | Fast responses, never blocks (ghosts instead) |

## Mood States

The seller's mood shifts based on your offers:

| Mood | Description |
|------|-------------|
| Eager | Wants to close — most flexible with counter-offers |
| Friendly | Open to negotiation, baseline mood |
| Cautious | Getting wary — smaller concessions |
| Angry | Near breaking point — minimal concessions |
| Blocked | Refuses further communication, deal is dead |

### What Affects Mood

- **Strong movement** (offer jumps 20%+ toward asking): Improves mood
- **Stagnation** (offer barely changes, <8%): Gradually drains mood
- **Re-bidding lower**: Drops mood by 2 levels (e.g., Friendly -> Angry)
- Some archetypes are **brittle** — after being in a good mood for 3+ rounds, any stagnation causes an extra mood drop

### First Offer Mood

Your opening offer sets the initial mood:

| Offer vs Asking | Starting Mood |
|----------------|---------------|
| >90% | Eager |
| 75-90% | Friendly |
| 60-74% | Cautious |
| <60% | Angry |

## Offer Severity

Offers are classified into three tiers based on what percentage of asking price you offer:

| Severity | Effect |
|----------|--------|
| Normal | Standard negotiation continues |
| Risky | Extra mood drain applied |
| Insulting | Instant block — negotiation over |

Thresholds vary by archetype. For example, a Dealer Pro considers anything below 78% risky and below 60% insulting, while a Clueless seller tolerates down to 65% before getting wary.

## Counter-Offer Logic

The seller's concession depends on:

1. **Your movement** — How much closer your offer moved toward their last counter
2. **Willingness band** — Movement maps to concession willingness (0-50% of their remaining margin)
3. **Mood multiplier** — Eager sellers concede 1.3x more, angry sellers only 0.3x
4. **Archetype multiplier** — Urgent sellers move fast (1.2x), scammers barely budge (0.4x)

As the seller's mood worsens, their **effective floor rises** — they become less willing to accept lower prices even if their actual minimum is lower.

## Response Timing

Sellers simulate realistic response behavior with three phases:

1. **Reading phase**: 1.5-3 seconds
2. **Thinking phase**: If the total delay exceeds 15 seconds, the seller sends a "thinking" message (e.g., "Give me a moment...")
3. **Typing phase**: Based on message length and archetype typing speed

### Response Speed by Archetype

| Archetype | Average Response |
|-----------|-----------------|
| Scammer | ~2 seconds |
| Urgent Seller | ~3 seconds |
| Curbstoner | ~7 seconds |
| Private Seller | ~8 seconds |
| Clueless | ~9 seconds |
| Flipper | ~10 seconds |
| Dealer Pro | ~11 seconds |
| Enthusiast | ~11 seconds |
| Grandmother | ~12 seconds |

## Offer Rules

- Seller **never accepts the first offer** — minimum 1 exchange required
- Offering **above asking price** triggers instant acceptance
- Re-bidding the same amount triggers mood penalties
- Deals expire after **2 game days** from agreement

## Selling Your Vehicle

When selling, NPC buyers approach with offers:
- Buyers have interest levels (0-1.0) that affect how high they'll go
- Buyer strategies include "split the difference" and "stretch" approaches
- The same movement-based concession system applies in reverse
- Buyers use their own max price based on interest level

## Seller Re-engagement

If negotiation goes dormant for **3 days**, the seller may ping you proactively to restart the conversation.

## Tips

- Start with a reasonable offer (75%+ of asking to stay in Friendly mood)
- Watch the mood shift through their messages
- If you see cautious language, make a bigger jump in your next offer
- Don't repeat the same offer or go lower — both cause severe mood damage
- Deals expire — close them within 2 game days
