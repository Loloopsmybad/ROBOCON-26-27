---
tags:
  - robocon
  - design
  - tr
  - br
project: ROBOCON 2026-27
---

# Design Sketchbook

> **Related:** [[Home]] | [[Part List]] | [[Trello Board — Tasks]]
> **Sources:** `DRAWINGS/14_11_26.excalidraw` (original sketch, 852 elements) and `DRAWINGS/2026-10-02-1817.excalidraw` (expanded, 1030 elements / 50 labels), plus four exported images in `DRAWINGS/TR/` and `DRAWINGS/BR/`. Text below is transcribed from the drawings. This note replaces the two old dated sketchbook notes.

## Original sketch (14 Nov) — design notes & decisions

### What's in the drawing

- **TR DESIGN** — front / top / side views: extrusion body, mecanum/omni wheels, clamp-like block holder, screw-jack lifting
- **BR DESIGN** — front / side views: extruded body to help climbing, secondary lifting wheels
- Rough work column + **Advancement** (process decisions) column + **ToDo** column
- 3 reference images: **ball-screw drive on an extrusion frame** · **complete NEMA 17 linear-actuator modules** · **T-slot extrusion profile**

### TR design (from sketch)

| Element | Notes (transcribed) |
|---|---|
| Body | "Body made of Aluminium extrusions" |
| Wheels | "Wheels: mechanum/omni (some work so will choose the one which is cheaper)" |
| Lifting | "Trapezoidal / Ball Screw Jack ?" · "BELT DRIVE / BALL SCREW DRIVE" (drive comparison noted) |
| Block holding | "Clamp like structure for holding blocks" — *block holding mech missing from sketch, acknowledged* |

### BR design (from sketch)

| Element | Notes (transcribed) |
|---|---|
| Climbing | "HOW will BR climb" — open question · "Extruded body for helping in climbing" |
| Lifting | "2ndry lifting wheels" |
| Holding + flipping | "PS: for now the block holding mechanism is not yet ready for BR as we also need to add ability to flip sky block" |

### BR algorithm (transcribed)

- Keep one Earth block first in tower area
- then stack sky block on the second earth block
- then lift both the two remaining blocks
- place them at the desired location

### Advancement — process decisions (transcribed summary)

- "We lack mechanical experience — we need that."
- **New workflow:** design → making rough prototype → identifying parts after testing → making proper CAD → making simulation **for the submission only** → then keep refining until time permits.
- Prototypes won't have exact measurements but are needed for testing.
- Parts identification comes first — only then can proper CAD be made.
- One prototype test is hoped for; **also need to make a map** (field map for autonomous work).
- Manthan and Bhumik have talked to a professor about budget; specifics to be shared.
- Open problem: **a good way to rotate/flip the Sky Block** — "currently sirf wahi pe issue hai" (that's the only issue right now).
- Start looking for parts to make TR and BR better, cheaply; budget is finite — "look in all fairness pay to win hai but we need to use our budget properly since we dont have infinite money glitch."

### ToDo (from the sketch)

- Look for parts
- Make the first prototype **starting with the base of the robot**
- Followed by CAD after identifying exact parts and measurements
- "Aur haan, map bhi banana hai"

## Expanded sketch (11 Dec) — images & dimensions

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
- "Clamp like structure for holding blocks" · "Body made of Aluminium extrusions" · "Wheels: mechanum/omni" — now settled: **mecanum, 100 mm ×4**

### Hand-written dimension sheet

![[WhatsApp Image 2026-12-11 at 1.10.34 AM.jpeg]]

Dimensions transcribed:
- Rail / overall length: **70 cm**
- Clamp rod height: **43.75 cm**
- Clamp width: **17.5 cm** (calc shown: `17.5/2 + 8.75 − 5 = 17.5`)
- Box to carry: **39 × 39 cm**
- Wheel diameter: **10 cm**
- Extrusion: "approx 30 mm — 0.8 mm extrusion" (verify: likely 3030 profile, as the T-nuts in the budget confirm)
- "Low pressure / High pressure" labels near the clamp — likely a pneumatic or suction assist concept; confirm intent

### Expanded Excalidraw notes (new vs 14 Nov)

- **MISC PARTS:** fasteners · wheel-to-motor hub · drill machine · hack saw · file · screw · grinder · multimeter · wire · connectors · mounting for PCB and other stuff
- Further down: **battery charger (LiPo charger)** · tape · vernier calliper · spanner set · plier
- "Low pressure" / "High pressure" annotations (two pairs) near the rough-work sketches
- All earlier text retained: TR/BR designs, BR algorithm, Advancement workflow, ToDo, "how will BR climb", "THIS IS MY OPINION PLZ SUGGEST IF YOU HAVE ANY BETTER!!"

## Status of open questions

| Question | Status (11 Dec) |
|---|---|
| Sky Block flip/rotation | **sketch exists** — rotating clamp on the BR holder; needs engineering |
| BR climbing | **concept sketch** — secondary lifting wheels stepping over the L1 edge |
| Mecanum vs omni | **resolved** — 100 mm mecanum ×4 in the budget |
| Block holding mechanism | **resolved for now** — BR = TR clamp + one change |
| Belt vs ball screw | ACME NEMA 17 + 1000 mm screw rod + linear actuators now in the budget |

## Related
- [[Part List]] — the current budget for these designs
- [[Game Field]] — the 600 mm L1 edge the BR climb must clear
- [[Game Objects — Blocks and Mustika]] — the 39 × 39 cm Earth Block the clamp must hold
- [[Trello Board — Tasks]] — CAD, simulation and assembly tasks
- [[Home]] — project index
