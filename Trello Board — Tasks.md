---
tags:
  - robocon
  - tasks
  - status
project: ROBOCON 2026-27
---

# Trello Board — Tasks

> **Related:** [[Home]] | [[TR Parts List]] | [[Design Sketchbook — 11 Dec]] | [[Electronics Overview]] | [[TR Motor & Driver]]
> **Board:** https://trello.com/b/2vJTUH8o/tasks · **Source:** exported JSON `C:\Users\Jay singh\Downloads\2vJTUH8o - tasks.json` (7 lists, 27 cards, checked 11 Dec 2026)

> [!warning] Important dates (cards #3, #4)
> - **31 Dec 2026 — registration deadline**
> - **31 Jan 2027 — submission of CAD models and simulations**

## Status at a glance

| List | Cards | Meaning |
|---|---|---|
| **To Do** | 14 | most work still ahead — CAD verification, assembly, code, simulation, power |
| **Doing** | 4 | TR CAD (card closed), electronics calcs, BR design finalisation, CAD drive |
| **Done** | 2 | TR design, BOM finalised |
| **RULE BOOK** | 1 | rulebook PDF (already in this folder) |
| **Important dates** | 2 | the two deadlines above |
| **For New recruits** | 4 | onboarding tasks |
| **Dimentions** | empty / closed list | — |

## Doing

| # | Card | Detail |
|---|---|---|
| 7 | Making CAD of TR — refer CAD file on drive | card marked closed; file location in card #23 |
| 8 | Calculations of required electronics parts of TR | see [[Electronics Overview]] and [[TR Parts List]] |
| 16 | Finalising BR design | see [[Design Sketchbook — 11 Dec]] (climb + rotating clamp) |
| 23 | CAD File — Drive update here for new files | [Google Drive folder](https://drive.google.com/drive/folders/1o5QbbTIB_stw8QQmSDyFD5bGEEm7Wo7w?usp=sharing) |

## To Do

| # | Card | Detail / link |
|---|---|---|
| 1 | Gazebo simulation map | card notes "maybe we'll shift to **MuJoCo**" — see [[Home]] ToDo on making the field map |
| 2 | Finalize BR design along with measurements | checklist: different motors? · dimensions different from TR? · other parts/mods? → answers partly in [[TR Parts List]] (8 motors question) and [[TR Motor & Driver]] |
| 5 | Start working on PCB | no notes yet |
| 10 | TR motor CAD unavailable | TPG36555126000-19KE has no CAD — a similar motor was used; **verify dimensions before simulation** ([motor page](https://robodo.in/products/planetary-gear-dc-motor-with-encoder-12v-315-rpm-2-5-n-m-torque-tpg36555126000-19ke)) |
| 11 | Verify dimensions of the TR CAD file | see the dimension sheet in [[Design Sketchbook — 11 Dec]] |
| 12 | Make a separate final copy of both robots; join/combine static bodies for simulation import | — |
| 13 | Set exact material of all parts in both robots | colour/material table in [[Game Field]]; budget in [[TR Parts List]] |
| 14 | Clamp mechanism left to be installed in TR | card closed; refer measurement drawing ([[Design Sketchbook — 11 Dec]]) |
| 15 | Install L-bracket in TR for base motors | [bracket](https://robu.in/product/universal-bracket-hd-ig-32-motor/) · [schematics PDF](https://trello.com/1/cards/6b1be5593051d7d74921ad82/attachments/6b1bebc6355c24e6c98abd1c/download/WSgZnJTEOy55bUgMJcnvnca9I3OrJCwe41fDpQo1.pdf) · official CAD unavailable → model a similar bracket for simulation ([[L Bracket]]) |
| 21 | TR assembly is left | — |
| 24 | Try to make a basic starter code for controller | Teensy 4.1 per budget — see [[Electronics Overview]] |
| 25 | Schematic for overall component arrangement | component list is in the requisite sheet → [[TR Parts List]] |
| 26 | Make map of the game for simulation in Gazebo | field dimensions: [[Game Field]] |
| 28 | Power management system "!!! — No clue yet, suggestions open" | **design ready, not built** → [[Power Management]] (power tree, wiring, fuses, component links); summary below |

## Done / RULE BOOK / New recruits

| List | # | Card | Detail |
|---|---|---|---|
| Done | 9 | Design of TR | "look at the design file" → [[Design Sketchbook — 14 Nov]] / [[Design Sketchbook — 11 Dec]] |
| Done | 22 | BOM is finalised | [budget Google Sheet](https://docs.google.com/spreadsheets/d/14QlX_KCAZNui5cAptNYZ7f0Z5InKQvl82F-7sBgHS4o/edit?usp=sharing) → [[TR Parts List]] |
| RULE BOOK | 27 | Rulebook PDF | attachment in Trello; local copy: [[ABU_Robocon_2027_Rulebook_V1.1-1.pdf]] |
| New recruits | 17 | Read the PDF, come up with strategy | start with [[Game Overview]] + [[Scoring & Winning]] |
| New recruits | 18 | Learn how to make PCB | card closed |
| New recruits | 19 | Get started with using CAD software | — |
| New recruits | 20 | How do you decide which parts to use? | start with [[TR Parts List]] + [[Robot Regulations]] |

## Suggested answer to card #28 — power management

> [!tip] Starting point for the power tree
> - **Battery:** 3S LiPo / Li-ion (11.1 V nominal / 12.6 V full) — legal (≤ 24 V nominal) and feeds the 12 V motors directly. See [[Electronics Overview]] §4.
> - **Main protection:** master switch + **hardwired red e-stop** (mandatory, §12.2), ~40 A main fuse, XT60 connectors, 12–14 AWG battery cable.
> - **Per-motor protection:** 10 A fuse per motor leg (right-size once Tauren stall current is measured), 470–1000 µF across each MDD10A input.
> - **Logic rail:** one **5 V / ≥5 A buck** for the Teensy + sensors — never tap logic off a motor driver.
> - **Charging:** LiPo balance charger (also in the sketchbook's misc-parts list), charge at 1C, store at 3.8 V/cell.
> - **Do not:** use lead-acid (banned), nRF24/LoRa radios (banned), or boost the motor rail — none are needed.
> - **Open:** BR may need a separate 6S rail later if the stepper jacks prove weak at 12 V — decide after bench tests.

## Reference links collected from the board

- CAD files: https://drive.google.com/drive/folders/1o5QbbTIB_stw8QQmSDyFD5bGEEm7Wo7w?usp=sharing
- BOM / budget: https://docs.google.com/spreadsheets/d/14QlX_KCAZNui5cAptNYZ7f0Z5InKQvl82F-7sBgHS4o/edit?usp=sharing
- Tauren motor page: https://robodo.in/products/planetary-gear-dc-motor-with-encoder-12v-315-rpm-2-5-n-m-torque-tpg36555126000-19ke
- Universal bracket (base motor): https://robu.in/product/universal-bracket-hd-ig-32-motor/
- Bracket schematics PDF: https://trello.com/1/cards/6b1be5593051d7d74921ad82/attachments/6b1bebc6355c24e6c98abd1c/download/WSgZnJTEOy55bUgMJcnvnca9I3OrJCwe41fDpQo1.pdf
- Board: https://trello.com/b/2vJTUH8o/tasks

## Related
- [[Power Management]] — full design for card #28 (not built yet)
- [[Home]] — project index
- [[TR Parts List]] — BOM referenced by cards #15, #22, #25
- [[Electronics Overview]] — electronics calculations (card #8) and power (card #28)
- [[Game Field]] — dimensions for the simulation map (cards #1, #26)
