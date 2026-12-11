---
tags:
  - robocon
  - mechanical
  - parts
  - aluminium-extrusion
project: ROBOCON 2026-27
---

# Aluminium Extrusion (T-Slot Profiles)

> **Related:** [[Home]] | [[L Bracket]]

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

## References
- [4040 profile CAD — GrabCAD](https://grabcad.com/library/4040-t-slot-aluminium-extrusion-profile-1)

## Related
- [[L Bracket]] — how the profiles join
- [[Home]] — project index
