---
tags:
  - robocon
  - electronics
  - motor
  - driver
project: ROBOCON 2026-27
---

# TR Motor & Driver

> **Related:** [[Electronics Overview]] | [[TR Parts List]] | [[ROBOCON 2026-27/Home]]

Motor: **TYHE TJX45RTZX8040** — planetary gear brushed DC motor (Robu.in) — ×6 units drive the TR wheels.

## Motor specifications (from listing spec sheet)

| Spec | Value |
|---|---|
| Operating voltage | **12 V DC** |
| Gearbox | Planetary, **19.2:1** |
| No-load speed | 365 RPM ±10 % |
| Rated speed | 288 RPM ±10 % |
| Rated torque | **0.96 N·m (96 N·cm)** |
| No-load current | 1 A |
| Rated current | **5 A** |
| Stall current | not listed → plan **15–30 A**; measure once motors arrive: stall ≈ 12 V ÷ winding resistance |
| Shaft | 7 mm, D-type, 20 mm long |
| Dimensions / weight | blank on sheet — check listing |

Derived: 288 RPM rated at a 100 mm wheel ≈ **1.5 m/s** (1.9 m/s no-load) — plenty for the Ground Area.

## Driver selection method

1. **Read the current figures** off the listing: rated 5 A, no-load 1 A, stall unlisted → estimate or measure.
2. **Continuous rating ≥ 2× rated current** → ≥ 10 A. Peak rating must swallow stall/startup spikes.
3. **Voltage range** covers 12 V with headroom (ideally 5–30 V).
4. **Logic compatibility** — ESP32 is 3.3 V; 5 V-only inputs need testing or a level shifter.
5. **Features** — PWM + direction control; current sensing / overcurrent / thermal protection preferred. Motor encoders (if any) wire to the **controller**, not the driver.

## Drivers that fit

| Driver | Rating | Verdict |
|---|---|---|
| **Cytron MD10C R3** | 13 A cont / 30 A peak, 5–30 V, 3.3 & 5 V logic | **best fit** — one per motor |
| **Cytron MDD10A** (dual) | 10 A cont per ch / 30 A peak, ~5–25 V | 3 boards cover all 6 motors |
| **BTS7960 (IBT-2)** | 43 A claimed, 5.5–27 V | cheapest; 3.3 V usually works — verify per unit |
| ~~L298N / L293D~~ | 2–3 A, huge voltage drop as heat | **do not use** — will overheat/fail |

## Wiring & protection checklist

- [ ] 10 A fuse per driver; ~40 A main fuse at the battery
- [ ] 16–18 AWG motor wires; 12–14 AWG battery main
- [ ] 470–1000 µF electrolytic across each driver's power input
- [ ] Logic rail separate from motor rail (buck regulator)
- [ ] Soft-start: ramp PWM in code, don't jump to 100 % duty
- [ ] Measure winding resistance (shaft still) → record the real stall current

## Speed & voltage facts

- **Speed ∝ voltage. Current ∝ load.** You can't "crank up the amps" — the motor draws whatever the load demands; a bigger supply changes nothing about speed.
- PWM duty = average voltage = speed: 100 % → 12 V → ~365 RPM no-load; 50 % → ~6 V → ~half speed.
- **Do not overvolt.** 13–15 V brief = tolerable but eats brush life; 18–24 V = winding overheating, brush arcing, stripped planetary gears — failure in minutes to hours. The rulebook caps battery nominal at 24 V, but **12 V is this motor's practical limit**.
- Need more top speed? The correct fix is a **lower gear-ratio variant of the same TYHE series** — not overvolting. Higher speed = less torque available for the same current.
- A 3S battery (11.1 V nominal, 12.6 V full) is fine: slight undervolt at nominal, brief +5 % at full charge, sag under load keeps the motor at or below 12 V.

## Key Takeaways

- 5 A rated → **≥ 10 A continuous driver**, peak ≥ stall (15–30 A): MD10C / MDD10A / BTS7960 class; L298N/L293D are out.
- Speed = voltage (PWM duty); torque cost = current. Overvolting trades motor life for speed — the wrong trade.
- 12 V motors → **3S battery**, not 24 V.
- Verify the variant: this TYHE family spans 74 N·cm/125 RPM to 96 N·cm/365 RPM — match the sheet to the exact SKU ordered.

## Related
- [[Electronics Overview]] — the full electronics plan
- [[TR Parts List]] — where the 6 motors + drivers land in the requisition
- [[ROBOCON 2026-27/Home]] — project index
