# Supported Maps

## West Coast USA (Primary)

The main BCM map with full feature support:

### Facilities
- Multiple garages across the map
- Delivery depots (PlanEx, general logistics)
- Fuel stations
- Mechanic shops
- Restaurants
- Warehouses
- Offices
- Residential areas
- Shops

### Special Locations
- Chinatown
- Dragstrip
- Trackside
- Belasco
- Cul-de-sac
- Depot area

### Police Features
- Radar spots with rotation
- Speed cameras
- Pursuit areas

## Italy (In Development)

Not yet supported. Test data exists for garages and basic facilities but is not ready for gameplay.

## Adding Map Support

BCM uses JSON configuration files for map data. Each map needs:
- `garages_[mapname].json` — Garage definitions
- `facilities.sites.json` — Facility locations
- `facilities.facilities.json` — Facility configurations
- Level JSON files for area definitions
