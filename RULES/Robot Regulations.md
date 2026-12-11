---
tags:
  - robocon
  - rules
  - robot
project: ROBOCON 2026-27
---

# Robot Regulations

> **Related:** [[Home]] | [[Game Overview]] | [[Scoring & Winning]]

Hard limits from Rulebook §11–12. The two robots (TR + BR) together weigh ≤ **60 kg**.

## Size & weight

| Constraint | TR | BR |
|---|---|---|
| **Start size** (before match) | ≤ 700 × 700 × 700 mm | ≤ 700 × 700 × 700 mm |
| **Fully extended in game** | ≤ 1400 × 1000 × 1200 mm | ≤ 1400 × 1000 × 1200 mm |
| Control | manual (operator) **or** automatic | **fully automatic only** |
| Carry limit | 3 blocks (0 with Mustika) | 2 blocks (0 with Mustika) |
| Operating area | Ground Area + Transfer Area | Transfer Area, L1, L2 |

- Combined weight of **both robots ≤ 60 kg**, including batteries, operator devices and cables used during the match. Setup/activation/retry devices (laptops, external start buttons) are excluded — and must be removed from the field before start or restart.

## BR-specific rules

- **Started only by a team member with a start switch** (on the robot or an excluded activation device) at the start signal or when a retry is acknowledged — then **zero manual intervention**.
- Must have a **remote Freeze/Resume** function: a team member can immediately pause all actuators and, with referee permission, resume. Using it is not counted as manual intervention. The referee may order a freeze before anyone (e.g., for a retry) enters a Shared Area.
- To cap a tower in the **L2 Shared Area, BR must be physically on L2**.

## Electronics & power

- **Battery nominal voltage ≤ 24 V** (series combinations included); any actual circuit maximum ≤ **42 V**; if there are multiple isolated power systems, each stays ≤ 42 V.
- Allowed power sources: **batteries, compressed air (≤ 600 kPa), and/or elastic force** — nothing else.
- **Prohibited:** lead-acid batteries, adhesive-sealed batteries, explosive/high-temperature energy sources; unsafe lasers (only **Class 1 or Class 2 per IEC 60825-1**, with the standard's safety measures).
- **Radio (Wi-Fi 802.11 / Zigbee 802.15.4 / Bluetooth only)** — for TR manual control, the BR start switch, and Freeze/Resume. The organizer does not guarantee venue signal quality.
- **No TR ↔ BR communication during the game.** No signalling or encoded information in either direction, and no person or external device may send information to BR — only the start switch and Freeze/Resume. BR must sense and decide with **its own onboard sensors**.
- **Suction mechanisms are allowed** if they leave no residue and don't damage the field or objects.

## Safety (§12)

- Every robot needs a **clearly visible, easily accessible, hardwired red emergency STOP button** — a remote e-stop is not permitted.
- No dangerous materials or mechanisms that could harm people, the venue or the field.
- **No flying mechanisms or drones** — strictly prohibited.
- Team members wear organizer-specified safety gear in all matches, test runs and setup.

## Logistics

- The organizer arranges robot transport; each team gets **one transport box**, max **1500 × 800 × 900 mm**, max gross weight **180 kg**.

## Key Takeaways

- Design to the **60 kg combined budget** — every gram on TR is a gram off BR.
- BR is an autonomous robot with a mission state machine; the only human I/O is the **start switch + Freeze/Resume**.
- Plan the extension mechanism around the envelope: **700 mm cube folded → 1400 × 1000 × 1200 deployed**.
- BR's onboard sensing must be good enough to work **blind** — no help from TR, no radio tips.
- Batteries ≤ 24 V nominal; e-stop hardwired; no drones.

## Related
- [[Game Overview]] — what the robots must actually do
- [[Game Objects — Blocks and Mustika]] — what they carry
- [[Scoring & Winning]] — the missions that drive the design
- [[Home]] — project index
