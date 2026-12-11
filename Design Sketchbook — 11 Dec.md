---
tags:
  - robocon
  - design
  - tr
  - br
project: ROBOCON 2026-27
---

# Design Sketchbook — 11 Dec

> **Related:** [[Home]] | [[TR Parts List]] | [[Design Sketchbook — 14 Nov]]
> **Sources:** `DRAWINGS/2026-10-02-1817.excalidraw` (1030 elements, 50 text labels) plus the four exported images under `DRAWINGS/TR/` and `DRAWINGS/BR/`. This is the expanded successor to the 14 Nov sketch — the process notes (Advancement, ToDo, BR algorithm) carry over unchanged.

## The four new images

### BR design — top / side / front views

![[1797006534725_image.png]]

- "Extruded body for helping in climbing" (vertical rails at the front)
- "2ndry lifting wheels" — rollers on the front rails
- **"PS: for now the block holding mechanism is SAME AS TR but with one minor change"** — the red sketch below it shows a **rotating clamp** (curved arrow), i.e. the Sky Block flip mechanism starting to take shape

### How will BR climb — sequence sketch

![[1797007240425_image.png]]

Eight side-view frames: the robot approaches the L1 edge → small front wheels rise onto the platform → body advances → rear wheels follow → robot fully on L1. This resolves the biggest open question from 14 Nov into a concrete **wheel-over-edge climbing concept**.

### TR design — isometric / side / front / top views

![[1797006560332_image.png]]

- the ball-screw jack in the top render matches the ACME NEMA 17 + 1000 mm screw rod now in the budget
- "Clamp like structure for holding blocks" · "Body made of Aluminium extrusions" · "Wheels: mechanum/omni (some work so will choose the one which is cheaper)" — now settled: **mecanum, 100 mm ×4**

### Hand-written dimension sheet

![[WhatsApp Image 2026-12-11 at 1.10.34 AM.jpeg]]

Dimensions transcribed:
- Rail / overall length: **70 cm**
- Clamp rod height: **43.75 cm**
- Clamp width: **17.5 cm** (calc shown: `17.5/2 + 8.75 − 5 = 17.5`)
- Box to carry: **39 × 39 cm**
- Wheel diameter: **10 cm**
- Extrusion: "approx 30 mm — 0.8 mm extrusion" (verify: this likely means 3030 profile, as the T-nuts in the budget confirm)
- "Low pressure / High pressure" labels near the clamp — likely a pneumatic or suction assist concept; confirm intent

## Expanded Excalidraw notes (new vs 14 Nov)

- **MISC PARTS:** fasteners · wheel-to-motor hub · drill machine · hack saw · file · screw · grinder · multimeter · wire · connectors · mounting for PCB and other stuff
- Further down: **battery charger (LiPo charger)** · tape · vernier calliper · spanner set · plier
- "Low pressure" / "High pressure" annotations (two pairs) near the rough-work sketches
- BR holder: "SAME AS TR but with one minor change" + rotation arrow (flip)
- All earlier text retained: TR/BR designs, BR algorithm, Advancement workflow, ToDo, "how will BR climb", "THIS IS MY OPINION PLZ SUGGEST IF YOU HAVE ANY BETTER!!"

## Status of open questions (from [[Design Sketchbook — 14 Nov]])

| Question | Status on 11 Dec |
|---|---|
| Sky Block flip/rotation | **sketch exists** — rotating clamp on the BR holder; needs engineering |
| BR climbing | **concept sketch** — secondary lifting wheels stepping over the L1 edge |
| Mecanum vs omni | **resolved** — 100 mm mecanum ×4 in the budget |
| Block holding mechanism | **resolved for now** — BR = TR clamp + one change |
| Belt vs ball screw | ACME NEMA 17 + 1000 mm screw rod + linear actuators now in the budget |

## Related
- [[TR Parts List]] — the current budget for these designs
- [[Game Field]] — the 600 mm L1 edge the BR climb must clear
- [[Game Objects — Blocks and Mustika]] — the 39 × 39 cm Earth Block the clamp must hold
- [[Home]] — project index
