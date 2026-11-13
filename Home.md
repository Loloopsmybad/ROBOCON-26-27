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

### Game & Rules
- [[Game Overview]] — theme & legend, two-robot concept, match format, contest dates, retry/violation summary
- [[Game Objects — Blocks and Mustika]] — the **2 block types** (Earth, Sky) + the Mustika: dimensions, weights, counts, handling rules
- [[Game Field]] — every area & level with dimensions, pillars, fences, colour/material spec table
- [[Scoring & Winning]] — transfer / tower / Mustika points, Sanctuary Mandate, ownership, tie-breakers
- [[Robot Regulations]] — size, weight, power, radio, safety & transport limits for TR and BR

### Design & Build Status
- [[Design Sketchbook — 14 Nov]] — TR/BR sketches, process decisions, ToDo, open questions (source: `DRAWINGS/14_11_26.excalidraw`)
- [[TR Parts List]] — TR requisition (source: `REQUISETS/REQUISITES - TR.csv`) — ₹12,300 known so far, prices pending
- Drawing file: [[14_11_26.excalidraw]] · folders: `DRAWINGS/` (sketches), `REQUISETS/` (parts CSVs), `ELECTRONIC PARTS/`, `NON-ELECTRONIC PARTS/` (to be filled)

> [!warning] Open design questions (as of 14 Nov)
> 1. **Sky Block flip/rotation mechanism** — the one unresolved issue
> 2. **How will BR climb** — ramp vs stairs, mechanism TBD
> 3. **Mecanum vs omni wheels** — cost decision
> 4. **Block holding mechanism** — missing on TR, not ready on BR
> 5. **Belt vs ball screw drive** for the lifting jacks

### Mechanical
- [[Aluminium Extrusion]] — 2020/2040/3030/4040 T-slot profiles, weights, joining, CAD
- [[L Bracket]] — 90° corner brackets for T-slot joints

### Electronics
- [[Electronics Overview]] — full TR/BR electronics plan: brains, drivers, sensors, power, legal comms channels
- [[TR Motor & Driver]] — TYHE TJX45RTZX8040 specs + driver selection (MD10C / MDD10A / BTS7960)

### Software
- *(firmware, control, vision notes go here — Game Field colours table is the starting point for HSV/RGB tuning)*

### Build & Scratch
- [[robocon]] — raw notes & scratchpad (idea inbox)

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

## How to use this folder
- Rules knowledge lives in the Game & Rules notes above; check the rulebook PDF itself for exact wording and field figures.
- Raw ideas go into [[robocon]] first; when a topic is fleshed out it gets its own note and a link here.
- Each subsystem (mechanical / electronics / software) gets its own note; this Home links everything.
- Part-specific facts (weights, slot sizes, CAD links) live in the part's own note — check there before ordering anything.
