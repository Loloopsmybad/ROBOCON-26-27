---
tags:
  - robocon
  - mechanical
  - parts
  - aluminium-extrusion
project: ROBOCON 2026-27
---

# Aluminium Extrusion (T-Slot Profiles)

> **Related:** [[ROBOCON 2026-27/Home]] | [[L Bracket]] | [[robocon]]

Modular framing system for the robot structure. Standardised aluminium profiles with T-slots on every face — everything bolts together with T-nuts and corner brackets, no welding, fully reconfigurable.

**CAD:** [4040 T-slot aluminium extrusion profile — GrabCAD](https://grabcad.com/library/4040-t-slot-aluminium-extrusion-profile-1)

## Profiles & Weights

> [!note] 550 mm reference
> The 550 mm column is the planned cut length in the current design — all raw weight estimates were done for that length.

| Profile | Section | Weight per 550 mm | Weight per metre | Typical fastener |
|---|---|---|---|---|
| **2020** | 20 × 20 mm | ~0.25–0.30 kg (250–300 g) | ~0.45–0.55 kg/m | M4/M5 T-nuts (slot ~6 mm) |
| **2040** | 20 × 40 mm | ~0.45–0.55 kg (450–550 g) | ~0.8–1.0 kg/m | M5 T-nuts (slot ~8 mm) |
| **3030** | 30 × 30 mm | ~0.45–0.55 kg (450–550 g) | ~0.8–1.0 kg/m | M5 T-nuts (slot ~8 mm) |
| **4040** | 40 × 40 mm | ~0.80–1.10 kg (800–1100 g) | ~1.5–2.0 kg/m | M6/M8 T-nuts (slot ~10 mm) |

*Weights assume standard wall thickness 6063-T5/T6. Confirm against the vendor datasheet — heavy-duty variants weigh noticeably more.*

## 3030 as balancing weight

> [!tip] Counterbalance idea
> The 3030 profile could potentially be used for the **balancing weight / counterbalance**:
> - **Handy mass** — a 550 mm 3030 stick is ~0.5 kg; multiple sticks (or inserts stuffed into the slot) scale the counterweight without any custom fabrication.
> - **Tunable** — it slides and clamps anywhere along a T-slot rail, so the balance point can be shifted during testing by just loosening a T-nut.
> - **Rigid mount** — bolts straight in with T-nuts; no brackets or special mounts needed.

## Joining methods

| Method | Use | Notes |
|---|---|---|
| **Corner / L brackets** ([[L Bracket]]) | 90° joints | 2 per joint minimum; strongest simple joint |
| Gusset plates | Load-bearing corners | Adds torsional stiffness |
| T-nuts + cap screws | Panels, motor mounts, mid-span accessories | Slide into slot anywhere — no drilling |
| Cast corner cubes | Compact 3-axis corners | Cleanest look, costlier |
| Splice / joiner plates | Extending length in-line | Weakest axis — avoid in primary structure |

## Design notes for the robot

- **4040** for the main chassis / spine (stiffness + motor mounts), **3030/2020** for superstructure and light brackets.
- Slots run the full length → wire routing, sensor mounts and cable clips can be added or moved later without redesign.
- Add **diagonal braces** — unbraced rectangular frames rack (collapse into a parallelogram) under side load.
- Cut ends must be **deburred and faced flat** — skewed cuts produce misaligned joints.
- Anodised looks cleaner, but raw extrusion is cheaper and fine for internal structure.

## Pros / Cons vs alternatives

| Property | T-slot extrusion | Steel square tube | Wood / ply |
|---|---|---|---|
| Modularity | fully bolt-on | welding/drilling | poor |
| Weight | medium | heavy for same stiffness | light but weak |
| Reuse next season | yes | no | no |
| Cost | higher per kg | low | lowest |
| Build precision | very high | low | low |

## Key Takeaways

- Profiles are named by cross-section: **2020 / 2040 / 3030 / 4040** (mm).
- Slot size decides the fastener: ~6 mm → M4/M5, ~8 mm → M5, ~10 mm → M6/M8.
- A 550 mm 3030 stick ≈ **0.5 kg** — a convenient tunable counterweight for the balancing mechanism.
- Brackets + T-nuts keep the whole structure reversible and reconfigurable between seasons.

## References
- [4040 profile CAD — GrabCAD](https://grabcad.com/library/4040-t-slot-aluminium-extrusion-profile-1)

## Related
- [[L Bracket]] — how the profiles join
- [[robocon]] — raw notes / idea inbox
- [[ROBOCON 2026-27/Home]] — project index
