---
tags:
  - robocon
  - design
  - tr
  - br
project: ROBOCON 2026-27
---

# Design Sketchbook — 14 Nov

> **Related:** [[Home]] | [[TR Parts List]] | [[robocon]]
> **Source:** `DRAWINGS/14_11_26.excalidraw` — TR and BR sketches with design notes, team decisions and open questions. Wording below is transcribed from the drawing.

## What's in the drawing

- **TR DESIGN** — front / top / side views: extrusion body, mecanum/omni wheels, clamp-like block holder, screw-jack lifting
- **BR DESIGN** — front / side views: extruded body to help climbing, secondary lifting wheels
- Rough work column + **Advancement** (process decisions) column + **ToDo** column
- 3 reference images pasted in: **ball-screw drive on an extrusion frame** · **complete NEMA 17 linear-actuator modules** · **T-slot extrusion profile**

## TR design (from sketch)

| Element | Notes (transcribed) |
|---|---|
| Body | "Body made of Aluminium extrusions" |
| Wheels | "Wheels: mechanum/omni (some work so will choose the one which is cheaper)" |
| Lifting | "Trapezoidal / Ball Screw Jack ?" · "BELT DRIVE / BALL SCREW DRIVE" (drive comparison noted) |
| Block holding | "Clamp like structure for holding blocks" — *block holding mech missing from sketch, acknowledged* |

## BR design (from sketch)

| Element | Notes (transcribed) |
|---|---|
| Climbing | "HOW will BR climb" — **open question** · "Extruded body for helping in climbing" |
| Lifting | "2ndry lifting wheels" |
| Holding + flipping | "PS: for now the block holding mechanism is not yet ready for BR as we also need to add ability to flip sky block" |

## BR algorithm (transcribed from the sketch)

- Keep one Earth block first in tower area
- then stack sky block on the second earth block
- then lift both the two remaining blocks
- place them at the desired location

## Advancement — process decisions (transcribed summary)

- "We lack mechanical experience — we need that."
- **New workflow:** design → making rough prototype → identifying parts after testing → making proper CAD → making simulation **for the submission only** → then keep refining until time permits.
- Prototypes won't have exact measurements but are needed for testing.
- Parts identification comes first — only then can proper CAD be made.
- One prototype test is hoped for; **also need to make a map** (field map for autonomous work).
- Manthan and Bhumik have talked to a professor about budget; specifics to be shared.
- Open problem: **a good way to rotate/flip the Sky Block** — "currently sirf wahi pe issue hai" (that's the only issue right now).
- Start looking for parts to make TR and BR better, cheaply; budget is finite — "look in all fairness pay to win hai but we need to use our budget properly since we dont have infinite money glitch."

## ToDo (from the sketch)

- Look for parts
- Make the first prototype **starting with the base of the robot**
- Followed by CAD after identifying exact parts and measurements
- "Aur haan, map bhi banana hai"

## Open questions (as of 14 Nov)

1. **Sky Block rotation/flip** — no mechanism chosen yet; BR must be able to flip caps to steal towers ([[Game Objects — Blocks and Mustika]])
2. **BR climbing** — route and mechanism unresolved (ramp 3500 mm / 150 mm stairs — [[Game Field]])
3. **Mecanum vs omni wheels** — cost decision pending
4. **Block holding mechanism** — missing from TR sketch, not ready for BR
5. **Belt drive vs ball screw drive** for the lifting jacks

## Related
- [[TR Parts List]] — the requisition for the parts this design needs
- [[Game Overview]] — what TR and BR must actually do in the match
- [[Game Objects — Blocks and Mustika]] — the objects being handled
- [[Home]] — project index
