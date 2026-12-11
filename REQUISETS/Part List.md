---
tags:
  - robocon
  - parts
  - bom
  - budget
project: ROBOCON 2026-27
---

# Requisitions & Budget — TR + BR

> **Related:** [[Home]] | [[Design Sketchbook]] | [[Electronics Overview]] | [[TR Motor & Driver]]
> **Sources:** `REQUISETS/REQUISITES .csv` (synced to the live sheet) · [Google Sheet](https://docs.google.com/spreadsheets/d/14QlX_KCAZNui5cAptNYZ7f0Z5InKQvl82F-7sBgHS4o/edit?usp=sharing)
> This note **supersedes** the earlier TR-only requisition (which listed 4 × TYHE motors and priced only ₹8,200).

## Summary

| Category | Line items | Subtotal |
|---|---|---|
| Mechanical & structural parts | 10 (sheet summary says 7) | **₹76,000** |
| Electronic parts | 5 (sheet numbers skip #5) | **₹72,300** |
| **GRAND TOTAL** | **12 (per sheet)** | **₹1,48,300** |

## 1. Mechanical & structural parts

| # | Item | Price per piece | Qty | Total | Notes |
|---|---|---|---|---|---|
| 1 | Aluminium extrusion | ₹1,000 per 1000 mm | 70 cm × 6 pcs | ₹4,200 | T-nuts below confirm **3030 profile** ([[Aluminium Extrusion]]) |
| 2 | L-brackets | ₹125 | 20 | ₹2,500 | T-slot joints ([[L Bracket]]) |
| 3 | Custom 3-D-printed parts | — | as needed | — | **CiPD 3D printer** |
| 4 | ACME NEMA 17 motor | ₹6,100 | 6 | ₹36,600 | combo: **NEMA 17 + 1000 mm screw rod** together |
| 5 | Acrylic sheet | ₹1,000 per 18×13 inch × 3 mm | 5 | ₹5,000 | decks / panels |
| 6 | Silicone sheet | ₹500 per 1 ft × 1 ft × 1 mm | 5 | ₹2,500 | gripper pads |
| 7 | Motor clamp | ₹410 | 8 | ₹3,280 | |
| 8 | T-nut for 3030 extrusion profile | ₹20 | 100 | ₹2,000 | confirms **3030** extrusion |
| 9 | L-bracket for base motor | ₹390 | 8 | ₹3,120 | |
| 10 | Linear actuator | ₹4,200 | 4 | ₹16,800 | |
| | **Total** | | | **₹76,000** | |

## 2. Electronic parts

| # | Item | Price | Qty | Total | Notes |
|---|---|---|---|---|---|
| 1 | Motor driver — **Cytron MDD10A** dual-channel | ₹3,000 | 4 | ₹12,000 | 2 motors per board → **8 channels** (see open item) |
| 2 | Mecanum wheels — 100 mm | ₹3,100 | 8 | ₹24,800 | mecanum **chosen** over omni |
| 3 | Stepper driver — DRV8825 (heatsink) / TB6600 | ₹500 | 3 | ₹1,500 | |
| 4 | **Teensy 4.1** development board | ₹5,000 | 2 | ₹10,000 | one per robot (replaces ESP32/Pi plan) |
| 6 | **Tauren TPG36555126000-19KE** | ₹2,000 | 12 | ₹24,000 | 12 V, 315 RPM, 2.5 N·m, **built-in encoder** |
| | **Total** | | | **₹72,300** | |

The separate **Pro-Range 600 PPR encoder** line (10 × ₹2,000) has been **removed from the sheet** — the Tauren motors' built-in encoders are now the intended odometry source.

## 3. Available in IIIT-D inventory (required, no cost)

fasteners · wheel-to-motor hub · drill machine · hack saw · file · screw · grinder · multimeter · wire · connectors · servo motor · ultrasonic sensor · mounting for PCB and other stuff

Also listed in the new sketchbook: **LiPo charger**, tape, vernier calliper, spanner set, plier.

## 4. What changed since the first TR-only list

- **Motors:** 4 × TYHE TJX45RTZX8040 → **12 × Tauren TPG36555126000-19KE** (₹2,000 each). Driver plan MDD10A ×2 → **×4**; the TYHE ramp-climb analysis in [[TR Motor & Driver]] stays useful as the selection method.
- **Lifting:** separate NEMA 17 + screw rod + couplers → **6 × combined ACME NEMA 17 + 1000 mm screw rod**, plus **4 × linear actuators**.
- **Controller:** ESP32 / Raspberry Pi plan → **2 × Teensy 4.1** — ⚠️ Teensy has **no radio**, so a legal Wi-Fi/BT/Zigbee module is still needed ([[Electronics Overview]]).
- **New parts:** 100 × T-nuts (3030 profile confirmed), 8 × motor clamps, 8 × base-motor L-brackets. Separate Pro-Range encoders dropped — the Tauren motors have built-in encoders.
- **Acrylic / silicone:** 2 + 2 spare → 5 + 5.
- **Wheels:** 100 mm mecanum ×8 (up from 4) — the mecanum-vs-omni question is settled.

## 5. Open items

- [ ] ⚠️ **12 Tauren motors but 4 × MDD10A boards = 8 channels** — need 2 more boards (6 total) or some motors are spares; confirm before ordering
- [ ] 12 motors vs 8 mecanum wheels — likely **6 per robot with spares**, or 4+4 drive + 4 climber/aux; confirm allocation
- [ ] Add a legal radio module (Teensy has no Wi-Fi/BT) for TR remote + BR start/Freeze-Resume
- [ ] Confirm Tauren rated/stall current from its datasheet (a listing says 0.8 A rated; verify before final fuse sizing)
- [ ] 3 stepper drivers vs 6 ACME NEMA 17s — confirm whether 3 axes + spares
- [x] Product links collected from the Trello board (below)

## Product links — every BOM item

*Online prices are reference only; the budget above uses your quoted prices.*

| Item | Product / reference link |
|---|---|
| Aluminium extrusion 3030 (₹1,000/m) | [EasyMech 1000 mm 30×30 extrusion — Robu](https://robu.in/product/easymech-1000-mm-30x30-4-t-slot-aluminium-extrusion-profile-silver/) |
| L-brackets (₹125) | [Aluminium extrusion accessories — Robu](https://robu.in/product-category/aluminum-extrusion/) · [90° bracket CAD — GrabCAD](https://grabcad.com/library/90-deg-corner-bracket-90-deg-for-20x20-profile-1) |
| Custom 3-D prints | CiPD 3D printer (in-house, no vendor) |
| ACME NEMA 17 + 1000 mm screw rod (₹6,100 combo) | [Lead screws — Robu](https://robu.in/product-category/3d-printer-parts/mechanical-parts/lead-screw) · [1000 mm ACME rod spec](https://inventosales.com/Mechanical-Parts/Mechanical-Parts-Lead-Screw) |
| Acrylic sheet 18×13×3 mm | [3 mm acrylic sheet listing — IndiaMART](https://indiamart.com/proddetail/3-mm-acrylic-transparent-sheet-2856441241155.html) — exact supplier to confirm |
| Silicone sheet 1 ft × 1 ft × 1 mm | [1 mm silicone sheet — IndiaMART](https://www.indiamart.com/proddetail/1mm-silicone-rubber-sheet-20290080448.html) — exact supplier to confirm |
| Motor clamp (₹410) | [Universal bracket HD IG-32 — Robu](https://robu.in/product/universal-bracket-hd-ig-32-motor/) (Trello #15) |
| T-nut for 3030 (₹20) | [EasyMech M5 sliding T-nut for 3030 — Robu](https://robu.in/product/easymech-m5-ms-sliding-t-nut-for-3030-series-aluminium-extrusion-profile-10-pcs) |
| L-bracket for base motor (₹390) | [Universal bracket — Robu](https://robu.in/product/universal-bracket-hd-ig-32-motor/) · [schematics PDF](https://trello.com/1/cards/6b1be5593051d7d74921ad82/attachments/6b1bebc6355c24e6c98abd1c/download/WSgZnJTEOy55bUgMJcnvnca9I3OrJCwe41fDpQo1.pdf) — official CAD unavailable |
| Linear actuator (₹4,200) | [100 mm / 1500 N / 12 V actuator — Robu](https://robu.in/product/linear-actuator-stroke-length-100mm7mm-s1500n12v) · [actuator category](https://robu.in/product-category/linear-actuator/) |
| Cytron MDD10A (₹3,000) | [Robu](https://robu.in/product/dual-channel-enhanced-13amp-dc-motor-driver-30a-peak) · [Robokits](https://robokits.co.in/motor-drives-drivers/cytron-dc-motor-drivers/cytron-dual-dc-motor-driver-5v-30v-10amp-mdd10a-original) |
| Mecanum wheels 100 mm (₹3,100 ea, 8 needed) | [4-piece basic set — Robu](https://robu.in/product/a-set-of-100mm-aluminium-mecanum-wheels-basic-bush-type-rollers-4-pieces/) — order 2 sets |
| DRV8825 / TB6600 (₹500) | [DRV8825 with heatsink — Robu](https://robu.in/product/drv8825-stepper-motor-driver-aluminum-heat-sink-good-quality/) |
| Teensy 4.1 (₹5,000) | [Teensy 4.1 — Robu](https://robu.in/product/buy-teensy-4-1-development-board) |
| Tauren TPG36555126000-19KE (₹2,000) | [Robodo](https://robodo.in/products/planetary-gear-dc-motor-with-encoder-12v-315-rpm-2-5-n-m-torque-tpg36555126000-19ke) · [Matha Electronics](https://mathaelectronics.com/product/planetary-gear-dc-motor-with-encoder-12v-315-rpm-2-5-n-m-torque-tpg36555126000-19ke) |

## Reference links (from the Trello board — [[Trello Board — Tasks]])

- **Budget Google Sheet:** https://docs.google.com/spreadsheets/d/14QlX_KCAZNui5cAptNYZ7f0Z5InKQvl82F-7sBgHS4o/edit?usp=sharing
- **CAD files drive:** https://drive.google.com/drive/folders/1o5QbbTIB_stw8QQmSDyFD5bGEEm7Wo7w?usp=sharing
- **Tauren TPG36555126000-19KE motor page:** https://robodo.in/products/planetary-gear-dc-motor-with-encoder-12v-315-rpm-2-5-n-m-torque-tpg36555126000-19ke
- **Universal bracket (base motor):** https://robu.in/product/universal-bracket-hd-ig-32-motor/
- **Bracket schematics PDF:** https://trello.com/1/cards/6b1be5593051d7d74921ad82/attachments/6b1bebc6355c24e6c98abd1c/download/WSgZnJTEOy55bUgMJcnvnca9I3OrJCwe41fDpQo1.pdf — official CAD unavailable, so model a similar bracket for simulation
- **Rulebook PDF:** [[ABU_Robocon_2027_Rulebook_V1.1-1.pdf]] (local copy)

## Related
- [[Trello Board — Tasks]] — task board with BOM finalisation, CAD and simulation status
- [[Design Sketchbook]] — drawings and dimensions behind these parts
- [[Home]] — project index
- [[Robot Regulations]] — size/weight limits this build must respect
