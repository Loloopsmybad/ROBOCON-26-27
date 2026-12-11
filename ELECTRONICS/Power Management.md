---
tags:
  - robocon
  - electronics
  - power
  - design
project: ROBOCON 2026-27
---

# Power Management System — Design (not built yet)

> **Related:** [[Home]] | [[Electronics Overview]] §4 | [[Trello Board — Tasks]] card #28 | [[Robot Regulations]]
> **Status:** ⚠️ **Design ready, hardware not built.** This is the build spec for Trello card #28 ("Power management system !!! — No clue yet").

## 1. Rulebook constraints (§11–12)

| Constraint | Value / consequence |
|---|---|
| Battery nominal voltage | ≤ **24 V** — 3S (11.1 V) or 6S (22.2 V) legal; 7S is not |
| Circuit voltage | ≤ **42 V** actual max |
| Allowed sources | batteries, compressed air (≤ 600 kPa), elastic force — **lead-acid prohibited** |
| Emergency stop | physical **hardwired red button on each robot** — remote e-stop not permitted |
| Weight | battery + wiring count toward the **60 kg combined** TR+BR budget |

## 2. Power tree

```mermaid
flowchart LR
  B["3S LiPo 11.1 V nom / 12.6 V full"] --> SW["Master switch"]
  SW --> ES["Hardwired red E-STOP (NC contacts)"]
  ES --> MF["40 A main fuse"]
  MF --> D["Distribution node (XT60)"]
  D --> F1["10 A fuse ×8 (per motor)"]
  F1 --> M["4 × MDD10A (8 channels) → 12 × Tauren motors — 2 more boards needed"]
  D --> F2["5 A fuse"]
  F2 --> ST["3 × DRV8825 → ACME NEMA 17 jacks"]
  D --> F3["3 A fuse"]
  F3 --> U["5 V / 5 A buck"]
  U --> T["2 × Teensy 4.1 + encoders + sensors"]
```

## 3. Wiring sequence (one robot; build two identical systems)

```
Battery (+) ──XT60── Master switch ── E-STOP (NC) ── 40 A main fuse ── Distribution block
                                                          ├── 10 A fuse ×8 ── MDD10A ×4 (2 motors each)
                                                          ├── 5 A fuse ────── DRV8825 ×3
                                                          └── 3 A fuse ────── 5 V buck ── Teensy + sensors
Battery (−) ──────────────────── common ground node ── all driver grounds + buck GND + Teensy GND (star)
```

- Use the **NC contacts** of the e-stop in series with the main positive: pressing it physically opens every motor rail. The e-stop must be on the robot, red, and easy to hit (§12.2).
- Keep the logic rail **after** the e-stop in this design (everything dies) — simpler and safer. If the team wants the Teensy to stay alive for diagnostics, put the buck before the e-stop instead and let the e-stop cut only the motor/stepper branches; decide before wiring.
- **Never** share one e-stop between robots. Separate battery, switch, e-stop and fuses per robot.

## 4. Current & fuse budget

| Branch | Load | Continuous estimate | Fuse |
|---|---|---|---|
| Drive motors | 12 × Tauren @ ~0.8 A rated (stall TBD) | ~9.6 A; measure after build | **10 A each** |
| Stepper jacks | 3 × DRV8825 @ ~1.2 A | ~4 A | 5 A |
| Logic | 2 × Teensy 4.1 + 10 encoders + sensors | ~1.5 A | 3 A |
| **Total** | | **~12 A continuous** | **40 A main** (surges/stall headroom) |

- Earlier 4 × TYHE worst case was 11.3 A continuous + 20 A stalls; the 10 A per-leg fuses are intended to trip on a held stall.
- A 3S 5000 mAh 30C pack can deliver 5 × 30 = **150 A** — far above anything this system draws; at ~15 A average, runtime ≈ 20 min (a 3-min match uses little of it).
- Size wires: **16–18 AWG** motor legs, **12–14 AWG** battery main. Add 470–1000 µF / 25 V across each driver's power input.

## 5. Components & links

| Item | Link |
|---|---|
| 3S LiPo (5000 mAh, 30C, XT60) | [3S LiPo category — Robu](https://robu.in/product-category/3-cell-lipo-11-1v-12-6v/) · [Lemon 5000 mAh 3S](https://robu.in/product/b-50c-5000-3s1p-xt60t) |
| LiPo balance charger | [Robu: lipo charger](https://robu.in/?s=lipo+charger) |
| XT60 + distribution block | [Power distribution module — Robu](https://robu.in/product/power-distribution-module) |
| 40 A main fuse (32 V mini blade) | [Robu](https://robu.in/product/40a-apm-atm-32v-mini-blade-style-car-insert-fuse) |
| Inline blade-fuse holders (10 A / 5 A / 3 A) | [Fuse holders — Robu](https://robu.in/product-category/fuse-holders/) |
| Emergency stop (one per robot) | [LAY37 DPST red mushroom — Robu](https://robu.in/product/ac-660v-10a-lay37-dpst-emergency-stop-push-button-switch) · [SE955 22 mm — Robodo](https://robodo.in/products/se955-mushroom-emergency-stop-push-button-switch) |
| Master power switch | [Robu: heavy duty switch](https://robu.in/?s=heavy+duty+switch) |
| 5 V / 5 A buck (logic rail) | [SY8205 5 A buck — Robu](https://robu.in/product/dc-dc-mp2482-sy8205-5a-buck-converter-module) |
| 470–1000 µF / 25 V capacitors | [Robu: 1000uF 25V](https://robu.in/?s=1000uf+25v) |
| Wire, connectors, heat shrink | [Wires & cables — Robu](https://robu.in/product-category/wires-cables/) |
| LiPo safe bag | [Robu: lipo bag](https://robu.in/?s=lipo+bag) |
| Multimeter / current clamp | already in IIIT-D inventory (budget note) |

## 6. Build steps (match the team's prototype-first workflow)

1. **Bench check battery & buck:** measure pack voltage (11.1–12.6 V), buck output exactly 5.0 V under a 3 A load.
2. **E-stop check:** continuity through NC contacts = 0 Ω released, open when pressed. Do this on both robots.
3. **Assemble distribution block** with labelled branches and fuses; solder XT60 pigtails, insulate with heat shrink.
4. **One motor branch first:** motor + MDD10A + Teensy PWM; measure actual stall current with a clamp meter → right-size the 10 A fuses.
5. **Add stepper + logic branches:** hard-accelerate the motors while the Teensy logs — if it browns out, add capacitance or separate the logic feed.
6. **Mount e-stops** where a human can slam them instantly; verify the whole robot goes dead.
7. **3-minute loaded test:** check fuse, buck and wire temperatures; nothing should be too hot to touch.

## 7. Charging & safety

- Charge at **1C** on a LiPo balance charger, in a **LiPo bag**, never unattended.
- Store at **3.8 V/cell** if unused for >2 days; never above 4.2 V/cell; never below ~3.3 V/cell under load.
- Check balance-lead polarity before connecting; no tape-damaged or swollen packs.
- Keep motor and logic rails separate at the distribution node; common ground only at the star point.

## 8. Open decisions before procurement

- [ ] Measure Tauren stall current → confirm 10 A per-motor fuses
- [ ] One pack mounted + one spare per robot, or more for a full test day?
- [ ] E-stop kills everything (current plan) or motor rails only?
- [ ] BR: 6S (22.2 V nominal) stepper rail later if the jacks are too weak at 12 V — still legal, decide after bench tests
- [ ] Final battery brand/capacity and charger model

## Related
- [[Electronics Overview]] — power tree context and voltage caveats
- [[Trello Board — Tasks]] — card #28, the task this closes
- [[Part List]] — BOM (encoders, motors, drivers) this system powers
- [[Robot Regulations]] — the rules behind every constraint above
- [[Home]] — project index
