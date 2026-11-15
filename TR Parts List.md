---
tags:
  - robocon
  - tr
  - parts
  - bom
project: ROBOCON 2026-27
---

# TR Parts List (Requisites)

> **Related:** [[Home]] | [[Design Sketchbook — 14 Nov]] | [[Robot Regulations]]
> **Source:** `REQUISETS/REQUISITES - TR.csv` — the Transporter Robot requisition

## The list

| # | Part | Qty | Est. price (₹) | Design role | Status |
|---|---|---|---|---|---|
| 1 | Aluminium extrusion | 70 cm × 6 pcs | — | TR chassis frame ([[Aluminium Extrusion]]) | profile size to confirm |
| 2 | L-brackets | 20 | — | T-slot joints ([[L Bracket]]) | |
| 3 | Custom 3D-printed parts | as needed | FREE | clamps / mounts for the block mechanism | |
| 4 | Motor → screw-rod coupler | 3 + 3 extra | — | couple NEMA 17 shaft to screw rod | |
| 5 | Screw rod | 3 + 3 extra | — | trapezoidal / ball screw jacks for lifting | |
| 6 | Acrylic sheet | 2 + 2 extra | — | deck / mounting panels | |
| 7 | Silicone sheet | 2 + 2 extra | — | gripper contact pads — grips the slippery cardboard blocks | |
| 8 | Metal sheet | — | — | TBD | purpose to define |

**Electronic parts (CSV rows 1–5):**

| # | Part | Qty | Est. price (₹) | Design role | Status |
|---|---|---|---|---|---|
| 1 | Motor driver — **Cytron MDD10A** (dual-channel, 2 TR motors/board) | 2 | — | drives all 4 TYHE motors — selection math in [[TR Motor & Driver]] | selected, price needed |
| 2 | Mecanum wheels — 100 mm dia | 4 | — | drivetrain; mecanum vs omni being decided on cost | pending decision |
| 3 | Motor — TYHE 96 N-cm 365 RPM 12 V 19.2:1 planetary gear DC motor (TJX45RTZX8040) | **4** | 2,050 each | wheel drive, 1 per wheel → 4-wheel mecanum X | priced |
| 4 | NEMA 17 stepper | 3 + 3 extra | — | drive the screw-rod lifting jacks | |
| 5 | Stepper drivers — DRV8825 (heatsink) / TB6600 | 3 | — | one per jack axis — see [[Electronics Overview]] §2 | selected, price needed |

**Known spend so far: ₹8,200** (4 × ₹2,050 motors). Every other line still needs a price — the CSV price column is empty.

## How the parts map to the TR design (from [[Design Sketchbook — 14 Nov]])

| Subsystem | Parts serving it |
|---|---|
| **Drivetrain** | 4 × TYHE planetary motors + 4 × 100 mm mecanum wheels (X config) |
| **Lifting mechanism** | 3 × NEMA 17 + 3 × screw rod + 3 × couplers → trapezoidal/ball screw jacks (sketchbook reference images: ball-screw on extrusion, complete NEMA 17 linear modules) |
| **Block handling** | clamp-like structure + silicone pads + custom 3D prints (still being designed) |
| **Frame** | 6 × 70 cm extrusion + 20 × L-brackets |
| **Panels** | acrylic sheets; metal sheet TBD |

## Observations & gaps

- **Drivetrain math:** 365 RPM at 100 mm wheels ≈ **1.9 m/s** top speed — plenty for the ground area; torque ≈ **9.8 kg·cm per motor** (96 N-cm) — healthy margin for a heavy chassis. TR payload is only 3 blocks ≈ 1.8 kg (carry limit), but robot self-weight counts too.
- **4 wheels = classic mecanum X config** — standard and well-supported; still decide mecanum vs omni on cost (if omni, 4 works fine too).
- The **"+3 extra" pattern** on steppers/couplers/screw rods = either 3 identical lifting axes or one full spare set.
- Motor line (₹2,050 × 4 = ₹8,200) is the biggest single item — worth a cheaper-alternative comparison before ordering.
- 70 cm sticks supersede the earlier 550 mm reference from [[robocon]].

## To fill in

- [ ] Prices for every part → estimated total
- [ ] Confirm extrusion profile (2020/3030) + slot size for the 20 L-brackets
- [ ] Mecanum vs omni decision
- [x] Electronic parts list → drafted in [[Electronics Overview]] (2 × MDD10A + 3 × stepper driver + ESP32/Pi stack)
- [ ] Metal sheet purpose/size

## Related
- [[Design Sketchbook — 14 Nov]] — the design these parts serve
- [[Aluminium Extrusion]] / [[L Bracket]] — frame parts
- [[Robot Regulations]] — size/weight limits this build must respect
- [[Home]] — project index
