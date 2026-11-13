---
tags:
  - robocon
  - rules
  - field
project: ROBOCON 2026-27
---

# Game Field

> **Related:** [[Home]] | [[Game Overview]] | [[Game Objects — Blocks and Mustika]]

Overall field: **11 000 × 11 000 mm**, split into Red and Blue team sides plus shared contested zones, on **three tiers** (Ground / L1 / L2). Detailed part drawings live in the separately-published Appendix document.

## Areas & dimensions

| Area | Size | What's there / rules |
|---|---|---|
| **Game Field** | 11 000 × 11 000 mm | outer Game Field Boundary fence all around |
| **Start/Retry Zones** | 2 × (700 × 700 mm) | both robots start fully inside; team chooses which zone for TR and which for BR; reused for retries |
| **Storage Area** | 1 000 × 2 000 mm (exclusive) | **20 Earth Blocks** placed here by the team at setup; stacking max **2 per column** |
| **Ground Shared Area** | 1 200 × 1 200 mm (shared) | **12 Sky Blocks** in alternating chessboard pattern on a 5×5 grid, exact centre empty |
| **Mustika Pillar** | cylinder h = 500 mm, ⌀ 270 mm | concave receptacle on top (⌀ 180 mm, depth 100 mm) holds the Mustika; surrounded by a **1 000 × 1 000 mm shared area** |
| **Level 1 (L1)** | 6 000 × 6 000 mm, **600 mm above ground** | Building Spots (exclusive + shared); accessed via **ramp (3 500 mm long)** or **stairs** (steps 300 × 1 000 × 150 mm); L1 Perimeter Barrier along the outer edges |
| **L1 Shared Area** | on the red/blue boundary of L1 | contested building zone |
| **L1 Retry Zone** | 700 × 700 mm | BR may restart here (only if it fully entered L1 at least once during the match) |
| **Transfer Area** | 1 000 × 1 000 mm | at L1's boundary; the TR↔BR exchange point; TR may enter here but no other part of L1 |
| **Level 2 (L2)** | 3 000 × 3 000 mm, **300 mm above L1** (900 above ground) | **entire platform is shared**; **no stairs** — BR climbs up from anywhere on L1; BR must be physically on L2 to cap an L2 tower |
| **Central Pillar** | cylinder h = 800 mm, ⌀ 270 mm | on L2; receptacle ⌀ 180 mm × 100 mm deep — where the Mustika is enshrined (250 pts) |
| **Building Spots** | 500 × 500 mm, green | target squares on L1 (exclusive + shared) and L2 (all shared) where Complete Towers must be built |

**Fences:** Game Field Boundary (outer edge) · **Center Divider** (runs along the centre line of Ground + L1, separating red from blue) · L1 Perimeter Barrier (stops robots/blocks falling off L1).

## Vertical geometry

- Ground → L1: **+600 mm** (ramp 3 500 mm long, or stairs with 150 mm steps)
- L1 → L2: **+300 mm** — total **900 mm** above ground
- TR never leaves the Ground Area (Transfer Area excepted); BR starts on the ground and does all the climbing.

## Colors & materials (for field builds and vision tuning)

Materials: **plywood + water paint**; both pillars are **PVC pipe ⌀ 270 mm** with a wooden cap, oil paint. All field dimensions have a **±5 %** manufacturing tolerance.

| Item | RGB |
|---|---|
| Ground Area Red / Blue | 240-210-210 / 170-210-230 |
| Ground Shared Area | 245-240-200 |
| Start/Retry Zone & L1 Retry Zone Red / Blue | 223-34-34 / 50-0-255 |
| Storage Area (Red / Blue) | 240-210-210 / 170-210-230 (same as team ground colour) |
| L1 Area & L1 Stairs Red / Blue | 235-180-160 / 150-215-220 |
| Ramp Red / Blue | 200-150-140 / 130-180-200 |
| **Building Spot (L1 & L2)** | **40-100-50 (green)** |
| Transfer Area Red / Blue | 245-170-60 / 60-170-245 |
| L1 Shared Area | 245-240-200 |
| L2 Area, L1/L2 side walls, L1 Perimeter Barrier | 190-190-185 |
| Mustika Pillar, Central Pillar, Field Boundary, Center Divider | 100-62-0 |

## Key Takeaways

- Field is 11 × 11 m with **three tiers** — 0 / 600 / 900 mm.
- Sky Blocks start in a **chessboard pattern** in the 1.2 × 1.2 m Ground Shared Area (centre of the 5×5 grid empty).
- The Mustika starts on a **500 mm pillar** on the ground and must end on the **800 mm Central Pillar on L2**.
- Building Spots are the **green 500 × 500 squares**; towers must sit fully on them.
- ±5 % tolerance on all field and object dimensions.

## Related
- [[Game Objects — Blocks and Mustika]] — what lives on this field
- [[Game Overview]] — how the match flows across the field
- [[Scoring & Winning]] — which spots earn which points
- [[Robot Regulations]] — build limits for TR & BR
- [[Home]] — project index
