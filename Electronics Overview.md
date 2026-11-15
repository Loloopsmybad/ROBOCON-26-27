---
tags:
  - robocon
  - electronics
  - plan
project: ROBOCON 2026-27
---

# Electronics Overview — TR & BR

> **Related:** [[Home]] | [[Robot Regulations]] | [[TR Parts List]] | [[TR Motor & Driver]]
> Constraint source: Rulebook §11–12. Generic beginner advice distilled for **this** build — TR and BR specifics below.

## Hard rule constraints (these drive every choice)

| Rule | Consequence |
|---|---|
| Battery nominal ≤ **24 V**, circuits ≤ **42 V** | 3S–6S packs legal, nothing above |
| Radio **only Wi-Fi / Zigbee / Bluetooth** (§11.9) | **nRF24L01 and LoRa are NOT allowed** |
| **No TR ↔ BR communication** (§11.11) | BR senses everything itself; independent state machines |
| BR manual I/O = start switch + Freeze/Resume only | those two are the radio-allowed exceptions |
| Hardwired red e-stop on **both** robots (§12.2) | physical button cuts power — no remote e-stop |
| TR + BR combined ≤ **60 kg** | electronics + battery mass counts |

## 1. Brains

| Robot | Controller | Why |
|---|---|---|
| **TR** | **ESP32 dev board** (×1) | manual or assisted-auto; enough PWM (LEDC 16 ch) for 4 DC motors + 3 steppers (step/dir); built-in Wi-Fi + BT for the remote |
| **BR** | **Raspberry Pi 5 (or 4B) + ESP32 co-processor** | Pi = vision, navigation, mission state machine; ESP32 = realtime motor/stepper control + Freeze/Resume listener. Jetson Orin Nano only if budget allows — "no infinite money glitch" |

Optional: an OpenMV H7 / ESP32-S3-CAM as a dedicated vision node for BR if the Pi's CPU budget gets tight.

## 2. Drivers (TR: 4 DC + 3 steppers)

TR motor = TYHE TJX45RTZX8040: **12 V, rated 2.81 A (official Tyhe page; listing said 5 A), no-load 0.76 A, stall 20 A confirmed** → driver must do **≥ 10 A continuous** (2× rule) with peak ≥ 20 A. Full math in [[TR Motor & Driver]].

| Option | Rating | Notes |
|---|---|---|
| **Cytron MD10C R3 ×4** | 13 A cont / 30 A peak, 5–30 V | best fit per motor; happy with 3.3 V and 5 V logic |
| **Cytron MDD10A ×2** (dual-ch) | 10 A cont/ch, ~30 A peak, ~5–25 V | 2 boards cover all 4 motors |
| **BTS7960 (IBT-2) ×4** | 43 A claimed, 5.5–27 V | cheapest; works with 3.3 V in practice — verify, add level shifter if flaky |
| ~~L298N / L293D~~ | 2–3 A, dumps voltage as heat | **will not survive this motor** |

**Steppers (NEMA 17 jacks):** DRV8825 with heatsink (1.5 A/phase) as minimum; **TB6600 (4 A)** comfortable for lifting duty. Set Vref to the motor's rated phase current. **Voltage caveat:** TB6600's 9 V minimum vs DRV8825's 8.2 V — see the converter notes in §4 Power.

## 3. Sensors

**TR (manual / assisted):** limit switches on clamp + jacks · ACS712 or INA226 current sensing per gripper (grip-closed detection) · encoders only if TR goes autonomous later.

**BR (fully autonomous — the real stack):**

| Sensor | Job |
|---|---|
| IMU — **BNO055** (fused) or MPU6050 | orientation + tilt for ramp/stairs and L1→L2 transitions |
| Wheel encoders (AS5600 magnets, or buy encoder variants) | odometry |
| **Down-facing camera** | green Building Spots (RGB 40-100-50), spot alignment |
| **Forward camera** | blocks (Earth 350 / Sky 200 mm), Transfer Area colours, Central Pillar (100-62-0) |
| 360° LiDAR (RPLidar C1/A1) — optional | robust localisation on L1/L2 if budget allows |
| IR reflectance array — optional | cheap line/edge-follow backup |
| Limit + bump switches | end-stops, handover/contact detection |

Calibration source for all colour work: the RGB table in [[Game Field]].

## 4. Power

| Item | Choice |
|---|---|
| Battery | **3S LiPo / Li-ion** (11.1 V nominal, 12.6 V full) straight into the 12 V motors — simplest and legal. 6S (22.2 V) only if headroom wanted, then buck down to 12 V |
| Capacity | 4 motors × 2.81 A rated = **~11.3 A continuous** (stall spikes 20 A each) → 3S ≥ 5000 mAh, ≥ 30C LiPo, or Li-ion pack with ≥ 40 A BMS keeps comfortable headroom |
| Distribution | main switch + **hardwired e-stop** cutting driver power/enable · ~40 A main fuse at battery + 10 A per motor leg + 20–25 A per MDD10A board (2 motors share one board input) · XT60/XT90 connectors |
| Logic rail | dedicated **5 V buck ≥ 5 A (25 W)** for ESP32 + Pi 5 — never tap logic off a driver's output; Pi 5 brownouts under camera+Wi-Fi load are a classic failure, so size for 5 A |

### Converters: what we do and don't need

**Terminology first:** transformers are AC-only. On a battery you need **DC-DC converters** — "buck" (step-down) / "boost" (step-up). Ordering a "step-up transformer 12 V" gets you a useless 230 V mains brick.

**Power tree:**
```
3S battery (11.1 V nom / 12.6 V full)
 ├─→ 4 × MDD10A → 4 × 12 V motors      — direct, NO converter
 ├─→ Stepper drivers (DRV8825/TB6600)  — direct, NO converter (caveat ↓)
 └─→ 5 V buck (step-down) → ESP32 + Pi — the one converter we DO need
```

- **Motor rail — no converter, no boost.** 3S straight into 12 V motors is the plan (slight undervolt at nominal, +5 % at full charge). A boost to "restore" 12 V adds weight, ~10–15 % loss, and a failure point for a 7 % speed difference nobody notices in-match.
- **Step-down — yes, one buck** for the 5 V logic rail (see Logic rail above).
- **Steppers — direct from battery, mind the driver's minimum voltage:** DRV8825 min 8.2 V → safe even with 3S sagging to ~9.5 V under load ✅ · TB6600 min 9 V → sag can dip near/below that → brownout resets mid-lift ⚠️. Jacks turn slowly and need torque, not speed → 12 V is enough; **prefer DRV8825**, or run TB6600s only on a healthy battery.
- **The one case a boost IS justified:** if bench tests show the jacks too weak/slow at 12 V (steppers step crisper at 24 V), add a small 12→24 V boost just for the stepper drivers — decide after testing, not before.
| Noise control | 470–1000 µF at each driver input, separate logic/motor rails, flyback protection |
| Wiring | 16–18 AWG motor runs · 12–14 AWG battery main |

## 5. Communication (legal channels only)

| Link | Channel | Notes |
|---|---|---|
| TR remote | **Wi-Fi or Bluetooth** | ESP32 AP + joystick app, BT gamepad, or BT serial modules (HC-05 class) |
| BR start switch | radio allowed | start signal only — no other info |
| BR **Freeze/Resume** | radio allowed | ESP32 listens for pause/resume — the only sanctioned external input to BR |
| TR ↔ BR | **prohibited** | both robots designed to operate blind to each other |
| ~~nRF24L01 / LoRa / hobby RC~~ | **not permitted** | §11.9 whitelists Wi-Fi/Zigbee/BT only |

## 6. Wiring, assembly, tools

Breadboard for prototyping → perfboard/custom PCB. JST-XH (balance leads), XT60 (power), screw terminals (drivers), ferrules + heat shrink. Tools: multimeter, soldering station, crimper, wire strippers, USB logic analyzer for debug, bench PSU if available.

## 7. Extras

OLED status display · LEDs for robot state · buzzer · **hardwired e-stops (mandatory)** · flyback diodes · optocoupling if driver logic is noisy.

## Build order (matches the team's new workflow — prototype → parts → CAD)

1. One motor + MD10C + ESP32 on the bench: PWM ramp, stall-current test, winding resistance
2. Full drivetrain bench: 4 motors wired, remote driving
3. 3-stepper jack test with limit switches
4. Integrate onto TR base; then BR autonomy stack (IMU + encoders first, camera second)

## Key Takeaways

- Driver sizing: **continuous ≥ 2× rated, peak ≥ stall** → MD10C / MDD10A / BTS7960 class for the 5 A TYHE motors.
- **Voltage sets speed; current follows load** — never "crank amps"; pick a lower gear-ratio variant if you need more speed (see [[TR Motor & Driver]]).
- BR autonomy minimum = IMU + encoders + 2 cameras; LiDAR optional.
- Comms whitelist is short — Wi-Fi/Zigbee/BT; nRF24/LoRa are out.
- 60 kg combined budget — battery weight is real weight.

## Related
- [[TR Motor & Driver]] — motor specs + driver math
- [[Robot Regulations]] — the rules behind every choice above
- [[TR Parts List]] — where these land in the requisition
- [[Game Field]] — colour table for sensor calibration
- [[Home]] — project index
