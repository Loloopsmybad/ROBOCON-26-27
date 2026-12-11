---
tags:
  - robocon
  - electronics
  - plan
project: ROBOCON 2026-27
---

# Electronics Overview — TR & BR

> **Related:** [[Home]] | [[Robot Regulations]] | [[Part List]] | [[TR Motor & Driver]]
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
| **TR** | **Teensy 4.1 ×1** (budget, 11 Dec) | realtime PWM for DC motors + steppers (step/dir) |
| **BR** | **Teensy 4.1 ×1** (budget, 11 Dec) | realtime control + encoders |
