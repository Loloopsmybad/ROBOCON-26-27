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

Motor: **TYHE TJX45RTZX8040** — planetary gear brushed DC motor (Robu.in) — **×4 units** drive the TR wheels (4-wheel mecanum X config).

> [!warning] Fleet update (11 Dec) — new motor selected
> The current requisition specs **8 × Tauren TPG36555126000-19KE** with **4 × MDD10A** drivers ([[TR Parts List]]). The TYHE analysis below remains valid as the **selection method and ramp-climb study**; see [[#Fleet update (11 Dec) — Tauren TPG36555126000-19KE|the Tauren section]] for the new motor's specs.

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
| Stall current | **20 A** — confirmed from official Tyhe TJX45RT page (was estimated 15–30 A); still verify by measuring winding resistance on arrival |
| Shaft | 7 mm, D-type, 20 mm long |
| Dimensions / weight | blank on sheet — check listing |

Derived: 288 RPM rated at a 100 mm wheel ≈ **1.5 m/s** (1.9 m/s no-load) — plenty for the Ground Area.

## Variant choice: stay 12 V / 19.2:1 (ramp-climb check)

Game rule recap: **TR never leaves the ground except the Transfer Area** (1000 × 1000 mm at L1's boundary, 600 mm up) → TR **must climb the 3500 mm ramp** to deliver blocks. That makes torque the deciding factor, not just speed.

| Ratio (12 V table) | No-load / rated speed | Rated torque | Speed @ 100 mm wheel | Verdict |
|---|---|---|---|---|
| 13.7:1 | 511 / 409 RPM | 0.38 N·m | 2.4 / 2.1 m/s | too fast, too weak for the ramp |
| **19.2:1 ✅** | **365 / 292 RPM** | **0.53 N·m** | **1.9 / 1.5 m/s** | **best balance — the SKU we priced** |
| 26.9:1 | 260 / 208 RPM | 0.74 N·m | 1.2 / 1.0 m/s | fallback if ramp traction fails |

**Ramp math:** 600 mm rise / 3500 mm run → sin θ ≈ 0.17 (~10°). TR ≈ 20 kg loaded (robot + 3 blocks) → ~33 N gravity pull + ~10 N rolling resistance (mecanum rollers are draggy) ≈ **43 N total → ~0.54 N·m per wheel** — right at the 19.2:1 rated torque, so the climb runs near continuous rating. Peak margin is safe: stall ≈ 3.7 N·m/wheel → ~7× headroom, no stalling. Speed stays ~1.5 m/s rated (26.9:1 would drop the 3-min harvest loop to 1.0 m/s).

- **SKU check before ordering:** Robu lists ZX8040 at **96 N·cm** rated, but Tyhe's table for 19.2:1 says **53 N·cm**. "ZX8040" is likely the **40 W winding** (Tyhe offers 20/40/60 W) which would genuinely give ~1 N·m → comfortable margin. Confirm with Robu which winding the ₹2,050 SKU is.
- **Bigger risk than motor torque:** mecanum rollers on a 10° ramp roughly halve traction — do a loaded single-motor ramp test before committing to 4. If it slips, no gear ratio fixes it (rubber-roller wheels or traction assist instead).

## Driver selection method

1. **Read the current figures** off the listing: rated 5 A, no-load 1 A, stall unlisted → estimate or measure.
2. **Continuous rating ≥ 2× rated current** → ≥ 10 A. Peak rating must swallow stall/startup spikes.
3. **Voltage range** covers 12 V with headroom (ideally 5–30 V).
4. **Logic compatibility** — ESP32 is 3.3 V; 5 V-only inputs need testing or a level shifter.
5. **Features** — PWM + direction control; current sensing / overcurrent / thermal protection preferred. Motor encoders (if any) wire to the **controller**, not the driver.

## Drivers that fit

| Driver | Rating | Verdict |
|---|---|---|
| **Cytron MD10C R3** | 13 A cont / 30 A peak, 5–30 V, 3.3 & 5 V logic | best single-motor fit — one per motor |
| **Cytron MDD10A** (dual) | 10 A cont per ch / 30 A peak, ~5–25 V | **recommended — 2 motors per board, only 2 boards for all 4** |
| **BTS7960 (IBT-2)** | 43 A claimed, 5.5–27 V | cheapest single-motor; 3.3 V usually works — verify per unit |
| ~~L298N / L293D~~ | 2–3 A, huge voltage drop as heat | **do not use** — will overheat/fail |

### Recommended setup: Cytron MDD10A ×2 (one board = 2 motors)

- **Per channel:** 10 A continuous ≥ 2 × 2.81 A rated ✅ (2× rule satisfied), 30 A peak ≥ 20 A stall ✅
- **Voltage:** 5–25 V covers the 12 V motor rail with headroom ✅
- **Logic:** PWM + DIR inputs, 3.3 V/5 V compatible per Cytron docs — verify on first bench test with the ESP32 (add a level shifter if a board proves 5 V-only)
- **Wiring:** 4 motors → 2 boards → 4 PWM + 4 DIR GPIOs on the ESP32 (LEDC has 16 channels — plenty)
- **Protection:** 10 A fuse per motor leg (trips on a held 20 A stall), 470–1000 µF per board input, common ground with the ESP32
- Alternative if budget wins: BTS7960 ×4 (one per motor, ~₹300 each) — same protection plan, but test every board's 3.3 V logic first

### Max speed & max power delivery check (can it give the motor everything?)

Winding resistance R ≈ 12 V ÷ 20 A stall = **0.6 Ω**. Two "full performance" conditions to verify:

**1. Max speed (365 RPM no-load @ 100 % duty):**
- Needs the **full 12 V** at the motor terminals. MOSFET H-bridge drop is milliohms (≪ 0.1 V at 0.76 A no-load) → motor sees ~12.0 V → **full speed delivered ✅**. (An L298N would drop 2–3 V ≈ 25 % speed loss — one more reason it's out.)

**2. Max power point (hardest acceleration):**
- A DC motor draws **half its stall current at max power** → 20 A ÷ 2 = **~10 A** (P_max ≈ V²/4R ≈ 60 W electrical at the motor).
- MDD10A channel: **10 A continuous / 30 A peak** → max-power bursts (launching, ramp entry) sit exactly at the continuous rating and are fine for seconds-to-minutes; **sustained 10 A running (e.g. holding against a wall at full throttle) will heat the board** — the onboard FET heatsink handles rated use; add airflow if you plan repeated max-power sprints.
- Normal duty — rated torque (ramp climb, cruising) = 2.81 A = 28 % of channel rating ✅.

**3. Both channels at once (2 motors per board):**
- Ratings are **per channel and independent** — both motors at rated 2.81 A (11.3 A combined) run indefinitely ✅; both at max-power 10 A (20 A combined) is within the board's total capability for bursts ✅.
- **Feed each board with 14 AWG + a 20–25 A board-level fuse** — the per-motor 10 A fuses protect the legs, but two motors' currents share one board input.
- Fleet worst case (4 motors all at max power): **40 A burst** from the battery — the 3S 5000 mAh ≥ 30C pack supplies 150 A, so no problem ✅.

## Wiring & protection checklist

- [ ] 10 A fuse per driver; ~40 A main fuse at the battery
- [ ] 16–18 AWG motor wires; 12–14 AWG battery main
- [ ] 470–1000 µF electrolytic across each driver's power input
- [ ] Logic rail separate from motor rail (buck regulator)
- [ ] Soft-start: ramp PWM in code, don't jump to 100 % duty
- [ ] Measure winding resistance (shaft still) → record the real stall current

## Official Tyhe TJX45RT page data (tyhemotors.com/tjx45rt, checked 16 Nov 2026)

The series is offered in **12 V and 24 V RS775 variants** — figures per variant:

| Parameter | 12 V version | 24 V version |
|---|---|---|
| No-load current | 0.76 A | 0.395 A |
| Rated current | **2.81 A** | 1.45 A |
| **Stall current (max draw)** | **20 A** | 10.3 A |

- **Max current draw = 20 A** (12 V variant) → driver peak rating ≥ 20 A; MD10C (30 A peak) and BTS7960 both clear it.
- **Max voltage for the series = 24 V**, but for our 12 V-rated units 12 V stays the practical ceiling (13–15 V brief = OK; 18–24 V = cooked windings / arced brushes).
- Extra curve data (24 V, 100:1, 3-stage sample): max instantaneous current **6.32 A**, max-power-point 3.36 A @ 24.3 W, max-efficiency point 1.58 A @ 41 %.
- **Fuse each motor at ~10 A** so a 20 A stall trips it; with 4 motors the pack sees 4 × 2.81 A ≈ **11.3 A continuous** plus stall spikes.

## Speed & voltage facts

- **Speed ∝ voltage. Current ∝ load.** You can't "crank up the amps" — the motor draws whatever the load demands; a bigger supply changes nothing about speed.
- PWM duty = average voltage = speed: 100 % → 12 V → ~365 RPM no-load; 50 % → ~6 V → ~half speed.
- **Do not overvolt.** 13–15 V brief = tolerable but eats brush life; 18–24 V = winding overheating, brush arcing, stripped planetary gears — failure in minutes to hours. The rulebook caps battery nominal at 24 V, but **12 V is this motor's practical limit**.
- Need more top speed? The correct fix is a **lower gear-ratio variant of the same TYHE series** — not overvolting. Higher speed = less torque available for the same current.
- A 3S battery (11.1 V nominal, 12.6 V full) is fine: slight undervolt at nominal, brief +5 % at full charge, sag under load keeps the motor at or below 12 V.

## Key Takeaways

- 2.81 A rated → **≥ 10 A continuous driver**, peak ≥ 20 A stall: **MDD10A ×2 (2 motors/board) recommended**, MD10C / BTS7960 also fit; L298N/L293D are out.
- Speed = voltage (PWM duty); torque cost = current. Overvolting trades motor life for speed — the wrong trade.
- 12 V motors → **3S battery**, not 24 V.
- Verify the variant: this TYHE family spans 74 N·cm/125 RPM to 96 N·cm/365 RPM — match the sheet to the exact SKU ordered.

## Fleet update (11 Dec) — Tauren TPG36555126000-19KE

The latest budget replaces the 4 × TYHE plan with **8 × Tauren** planetary gear motors with built-in single-channel encoders ([product page](https://mathaelectronics.com/product/planetary-gear-dc-motor-with-encoder-12v-315-rpm-2-5-n-m-torque-tpg36555126000-19ke)).

| Spec | Value |
|---|---|
| Model | TPG36555126000-19KE (36 mm gearbox, **19:1**) |
| Operating voltage | **12 V DC** |
| Rated speed / torque | **315 RPM · 2.5 N·m** (page bullet says 5 N·m — title/description say 2.5 N·m; verify) |
| Rated current | **0.8 A** per one listing (verify on datasheet) |
| Shaft | 8 mm, D-type, 20 mm |
| Weight | ~500 g |
| Encoder | built-in single-channel output → odometry without the separate Pro-Range units on these motors |
| Stall current | not published — measure winding resistance on arrival |

**Driver check:** 8 motors → **4 × MDD10A** (2 per board), 10 A continuous/channel. At 0.8 A rated that is enormous headroom; even with a stall current of several amps per motor the boards are comfortable. Keep the 10 A per-motor fuses until the real stall figure is measured, then right-size them.

**Motor count ambiguity:** 8 motors but only 4 mecanum wheels in the budget — likely **4 for TR + 4 for BR**. Confirm before finalising the wiring/controller pin map.

## Related
- [[Electronics Overview]] — the full electronics plan
- [[TR Parts List]] — where the 8 motors + drivers land in the requisition
- [[ROBOCON 2026-27/Home]] — project index
