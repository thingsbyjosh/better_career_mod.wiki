# Parts Shop (O'Really Auto Parts)

## Overview

O'Really Auto Parts is a vehicle parts store accessible through the in-game browser at `oreally.com`. It allows you to browse, preview, and purchase parts for your vehicles with multiple delivery options.

## Browsing Parts

The shop opens in **half-screen mode** — the left side shows the parts catalog while the right side provides a **live 3D preview** of your vehicle with an orbit camera.

### Categories

- **All Parts** — Browse the complete slot hierarchy (Body, Paint, License Plate, etc.)
- **Cargo Parts** — Filtered list of cargo-compatible parts (only available if your vehicle supports cargo)

### Slot Tree

Parts are organized by vehicle slot in an expandable tree:
- The Body slot auto-expands on entry
- Secondary roots (Paint, License Plate, etc.) are grouped under an "Other" divider
- Wheels are auto-grouped by size (e.g., "17" wheels", "18" wheels") when a slot has 20+ parts

### Search

A full-text search bar filters across part names, descriptions, and slot names with real-time results (200ms debounce). Matching slots auto-expand during search.

### Vehicle Selector

If you have multiple vehicles spawned, a dropdown in the header lets you switch between them. Each vehicle loads its own parts catalog and cart.

## Part States

Each part in the catalog shows a color-coded badge:

| State | Badge | Actions |
|-------|-------|---------|
| Installed | Green | "Add New" (buy duplicate), "Preview" |
| In Inventory | Blue | "Preview" (toggle install) |
| In Cart | Orange | "Preview" (compare) |
| New | None | Price shown, "Add" button |

## Cart

- Items appear as **chips** at the bottom of the screen showing name, price, and a remove button
- Cart is **persistent** — saved per vehicle and survives exiting the shop
- On re-entry with an existing cart, a **recovery prompt** asks to resume or start fresh

## Pricing

| Component | Amount |
|-----------|--------|
| Part markup | 2x vanilla part value |
| Sales tax | 7% of subtotal |
| Delivery fee (Delivery/Full Service) | 25% of part price + $5 per weight unit |
| Installation fee (Full Service only) | $5,000 flat |

**Cargo parts are exempt** from both delivery and installation fees.

## Delivery Options

Three options are available at checkout:

### Pickup (Default)
- **Cost**: Free
- Parts are ordered and must be collected from a warehouse location
- Order status: Ordered → In Transit → Delivered (when you arrive at the pickup point)

### Delivery
- **Cost**: Delivery fee only
- Parts are shipped directly to your garage — you install them yourself
- Order completes immediately after purchase

### Full Service
- **Cost**: Delivery fee + $5,000 installation
- Parts are delivered AND professionally installed on your vehicle
- Uses the game's native part installation system
- Order completes immediately with parts installed

## Checkout Flow

1. Click "Checkout" in the cart bar
2. Review your items and select a delivery method
3. The modal shows: Subtotal, Tax, Delivery fee, Installation fee, and Total
4. Your bank balance is validated — if insufficient, the confirm button is disabled
5. On confirm: bank is debited, orders are created, and you're redirected to the Orders page

## Order Tracking

The **My Orders** tab shows:

### Active Orders
- Order ID, status badge, part name, vehicle, delivery type, price, and date
- Status colors: Orange (Ordered), Blue (In Transit), Green (Delivered), Red (Cancelled)

### Order History
- Completed and cancelled orders sorted by most recent
- Shows both creation and completion dates

## Language

A language toggle in the header switches between English and Spanish (ES marked as beta).

## Accessing O'Really

- **Browser**: Navigate to `oreally.com` in the XP Desktop browser
- **Desktop**: Vehicle Parts icon on the XP Desktop (if available)
