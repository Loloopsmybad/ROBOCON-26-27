---
tags:
  - robocon
  - robocon-2027
  - index
project: ROBOCON 2026-27
---

# ROBOCON 2026-27 — Home

> **Season:** ABU Robocon 2027 — *"The Pursuit of Mustika Nusantara"*
> **Host:** Solo, Indonesia — Edutorium UMS · **Contest day:** 29 Aug 2027
> **Rulebook:** [[ABU_Robocon_2027_Rulebook_V1.1-1.pdf]] (V1.1, Oct 2026)

## Map of Content

### RULES/ — game & regulations

- [[Game Overview]] — theme & legend, two-robot concept, match format, contest dates, retry/violation summary
- [[Game Objects — Blocks and Mustika]] — the **2 block types** (Earth, Sky) + the Mustika: dimensions, weights, counts, handling rules
- [[Game Field]] — every area & level with dimensions, pillars, fences, colour/material spec table
- [[Scoring & Winning]] — transfer / tower / Mustika points, Sanctuary Mandate, ownership, tie-breakers
- [[Robot Regulations]] — size, weight, power, radio, safety & transport limits for TR and BR

### DESIGN/ — sketches & task status

- [[Design Sketchbook]] — one merged note for both drawings: original TR/BR sketches, process decisions, BR algorithm, the four new images, hand-written dimensions, open questions
- [[Trello Board — Tasks]] — full board (27 cards, 7 lists) from [trello.com/b/2vJTUH8o/tasks](https://trello.com/b/2vJTUH8o/tasks), incl. CAD/PCB/simulation/assembly tasks, reference links and **⚠️ 31 Dec registration + 31 Jan CAD/sim submission** deadlines

### REQUISETS/ — parts & budget

- [[Part List]] — **full budget: ₹1,48,300** (mechanical ₹76,000 + electronics ₹72,300), all line items (10 mechanical + 5 electronic), product links, inventory items and open items
- `REQUISETS/REQUISITES .csv` — the source sheet ([Google Sheet](https://docs.google.com/spreadsheets/d/14QlX_KCAZNui5cAptNYZ7f0Z5InKQvl82F-7sBgHS4o/edit?usp=sharing))

> [!warning] Open design questions (as of 11 Dec)
> 1. **Sky Block flip** — rotating-clamp sketch exists, mechanism not engineered yet
> 2. **BR climbing** — wheel-over-edge concept sketched; needs test
> 3. **12 Tauren motors vs 8 wheels and 8 driver channels** — spares or 4 more MDD10A boards?
> 4. **Teensy has no radio** — add legal Wi-Fi/BT module for TR remote + BR start/Freeze-Resume
> 5. **BR vision** — no camera/SBC in the budget yet; autonomy needs it

> [!success] Locked decisions (11 Dec budget)
> - **12 × Tauren TPG36555126000-19KE** (12 V, 315 RPM, 2.5 N·m, built-in encoder) + **4 × Cytron MDD10A** (2 motors/board)
> - **8 × 100 mm mecanum wheels** (mecanum chosen over omni) · **2 × Teensy 4.1** controllers
> - **6 × ACME NEMA 17 + 1000 mm screw rod** and **4 × linear actuators** for lifting
> - **3030 extrusion profile** confirmed by the 100 × T-nuts in the budget
> - Power: **3S battery**, no boost, single **5 V/5 A buck** for logic (unchanged)
> - Budget total: **₹1,48,300**; earlier 16 Nov TYHE analysis kept in [[TR Motor & Driver]] as the selection method

### MECHANICAL/ — structural parts

- [[Aluminium Extrusion]] — 2020/2040/3030/4040 T-slot profiles, weights, joining, CAD
- [[L Bracket]] — 90° corner brackets for T-slot joints

### ELECTRONICS/ — systems & power

- [[Electronics Overview]] — full TR/BR electronics plan: brains, drivers, sensors, power, legal comms channels
- [[TR Motor & Driver]] — 12 × Tauren fleet + the earlier 4 × TJX45RTZX8040 analysis kept as the selection method
- [[Power Management]] — buildable power tree, wiring diagram, fuse/current budget, component links (Trello card #28; **design ready, not built**)

### DRAWINGS/ — source sketches (not notes)

`14_11_26.excalidraw` · `2026-10-02-1817.excalidraw` · exported images in `TR/` and `BR/` (embedded in [[Design Sketchbook]])

## Quick Reference

| Thing | Value |
|---|---|
| Theme | "The Pursuit of Mustika Nusantara" |
| Venue | Edutorium UMS, Solo, Indonesia |
| Contest date | **29 Aug 2027** (arrival 27th, test-run 28th) |
| Match length | exactly **3 minutes**, no early win |
| Robots | **TR** (manual/auto) + **BR** (fully autonomous) |
| Start size | each robot ≤ **700 × 700 × 700 mm** |
| Extended size | ≤ 1400 × 1000 × 1200 mm |
| Combined weight | ≤ **60 kg** (TR + BR incl. batteries) |
| Blocks | **2 types:** 20 Earth Blocks/team + 12 shared Sky Blocks |
| Mustika | Mikasa V300W volleyball, **250 pts**, on the Central Pillar (L2) |
| Tower recipe | Earth → Earth → Sky on a green 500 × 500 Building Spot |
| Carry limits | TR 3 · BR 2 · 0 with Mustika |
| Sanctuary Mandate | 2 Complete Towers standing, ≥1 in a Shared Area |
| Power limit | ≤ 24 V nominal battery, ≤ 42 V in circuits |
| Radio | Wi-Fi / Zigbee / Bluetooth only; **no TR↔BR comms** |
| E-stop | hardwired red button on both robots |
| Budget | **₹1,48,300** — mechanical ₹76,000 + electronics ₹72,300 ([[Part List]]) |
| Fleet | 12 × Tauren 12 V motors · 4 × MDD10A (8 channels — gap!) · 2 × Teensy 4.1 · 8 × 100 mm mecanum |
| **Registration deadline** | **31 Dec 2026** |
| **CAD + simulation submission** | **31 Jan 2027** ([board tasks](https://trello.com/b/2vJTUH8o/tasks)) |

## How to use this folder

- This Home is the only index; every note is reachable from the sections above.
- `RULES/` = the game and its regulations; `DESIGN/` = sketches and task status; `REQUISETS/` = parts and budget; `MECHANICAL/` and `ELECTRONICS/` = subsystem notes; `DRAWINGS/` = source drawing files.
- Check the rulebook PDF for exact wording and field figures; check [[Part List]] before ordering anything.
