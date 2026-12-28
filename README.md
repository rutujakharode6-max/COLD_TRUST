# Cold_Trust: From Clinic Fridge to Doorstep

[![Platform](https://img.shields.io/badge/Hardware-FireBeetle%202%20ESP32--E-0e7490?style=flat-square)](docs/SYSTEM_ARCHITECTURE.md)
[![Simulator](https://img.shields.io/badge/Simulation-Velxio-0f766e?style=flat-square)](https://velxio.dev)
[![Integrity](https://img.shields.io/badge/Audit%20Log-SHA--256%20Hash%20Chain-155e75?style=flat-square)](tools/verify_log.py)
[![License: MIT](https://img.shields.io/badge/License-MIT-334155?style=flat-square)](LICENSE)

> **A low-cost insulated vial holder and a smart clinic-fridge monitor that predicts spoilage, controls access, and keeps a tamper-evident record.**

*We tell clinics when their vaccines will spoil before they do, protect the vial in the worker's hand, and prove what happened afterwards.*

![Cold_Trust Overview](assets/overview_banner.png)

---

## Table of Contents

- [Demo & Resources](#demo--resources)
- [The Problem & Evidence](#the-problem--evidence)
- [System Overview](#system-overview)
- [Scientific Principles](#scientific-principles)
- [Part A: Cold_Trust Smart Fridge Monitor](#part-a-cold_trust-smart-fridge-monitor)
  - [Core Features](#core-features)
  - [Hardware & Retail Cost Breakdown](#hardware--retail-cost-breakdown)
  - [Wiring Reference](#wiring-reference)
  - [How to Run the Simulation](#how-to-run-the-simulation)
  - [Operating Guide & Serial Commands](#operating-guide--serial-commands)
  - [Step-by-Step Demo Walkthrough](#step-by-step-demo-walkthrough)
  - [Configuration Settings](#configuration-settings)
  - [Troubleshooting](#troubleshooting)
- [Part B: Insulated Vial Holder](#part-b-insulated-vial-holder)
- [Tamper-Evident Log Format & Verifier Tool](#tamper-evident-log-format--verifier-tool)
- [Validation Plan & Current Status](#validation-plan--current-status)
- [Affordability & Cost Comparison](#affordability--cost-comparison)
- [Limitations & Production Hardening](#limitations--production-hardening)
- [Repository Structure](#repository-structure)
- [References](#references)
- [Credits & License](#credits--license)

---

## Demo & Resources

| Resource | Link / Path |
| :--- | :--- |
| **Demo Video (14.5 MB, MP4)** | [`demo/cold_trust_demo.mp4`](demo/cold_trust_demo.mp4) |
| **Project Slide Deck (PDF)** | [`docs/Cold_Trust_Presentation.pdf`](docs/Cold_Trust_Presentation.pdf) |
| **Velxio Simulation** | *URL pending — simulated on [Velxio](https://velxio.dev) using FireBeetle 2 ESP32-E (Arduino)* |
| **System Architecture Docs** | [`docs/SYSTEM_ARCHITECTURE.md`](docs/SYSTEM_ARCHITECTURE.md) |
| **Vial Holder Design Docs** | [`docs/VIAL_HOLDER_DESIGN.md`](docs/VIAL_HOLDER_DESIGN.md) |
| **Hash-Chain Log Verifier** | [`tools/verify_log.py`](tools/verify_log.py) |

> **Note on links:** The simulation walkthrough video and full slide deck are committed directly to this repository. Once a public Velxio share link is added, it will be linked in the table above.

---

## The Problem & Evidence

Rural clinics lose vaccines when power fails or a fridge door is left open—and even after leaving the carrier, a vial held in a health worker's hand between houses faces an unprotected **last-meter gap**.

![Last-meter cold-chain gap](assets/problem_gap.png)

- **Invisible damage:** A heat-damaged vaccine looks identical to a potent one.
- **High heat sensitivity:** Oral polio vaccine (OPV) sits in WHO's most heat-sensitive category (**Group A**) *(WHO, Immunization in Practice 2015, Module 2)*.
- **Documented excursions:** Out-of-range temperatures were frequently observed at peripheral facilities and during transport across 10 Indian states *(Murhekar et al., Bull World Health Organ 2013;91:906-913)*.
- **Limits of labels and spot checks:** Vaccine vial monitors (VVMs) track cumulative heat but may be unreliable at high temperatures *(PMC3385236)*, and a CDC simulation found no non-continuous checking routine caught every temperature excursion *(CDC Stacks 119983)*.
- **No proof afterwards:** Paper temperature logs can be altered, leaving no verifiable record of temperature history or fridge access.

---

## System Overview

Cold_Trust pairs **active monitoring at the clinic fridge** with **passive thermal protection in the worker's hand**:

![Cold_Trust two-part system overview](assets/system_overview.png)

| Part | Where It Lives | Purpose |
| :--- | :--- | :--- |
| **Part A: Cold_Trust Monitor** | Clinic vaccine fridge | Predicts spoilage (`Unsafe in X min`), gates access via NFC ID cards, alarms on forced entry, logs tamper-evident history, and runs through power cuts. |
| **Part B: Insulated Vial Holder** | Health worker's hand | Reusable single-vial sleeve with reflective shell, foam insulation, and cooling ring. Keeps the VVM label visible with no modification to the vial or vaccine. |

---

## Scientific Principles

![Scientific principles behind Cold_Trust](assets/scientific_principles.png)

1. **Slow and absorb heat:** `Q = U × A × ΔT`
   Foam insulation lowers `U`, a white reflective shell cuts radiant heat gain, and a melting ice or phase-change material (PCM) ring absorbs incoming heat at a steady temperature plateau.
2. **Predict spoilage:** `t = (8 - T) / slope`
   A straight-line fit over recent temperature readings computes the warming rate (`°C/min`) so the screen warns staff how many minutes remain before crossing `8 °C`.
3. **Prove integrity:** `h(n) = SHA-256(h(n-1) | entry n)`
   Every log entry commits to the SHA-256 digest of the entry immediately before it. Modifying, reordering, or deleting any field breaks every subsequent hash.

---

## Part A: Cold_Trust Smart Fridge Monitor

Verified end-to-end in **Velxio** on a **DFRobot FireBeetle 2 ESP32-E**.

![Cold_Trust Monitor Architecture](assets/monitor_architecture.png)

### Core Features

| # | Feature | Behavior |
| :---: | :--- | :--- |
| 1 | **Spoilage prediction** | Linear trend fit over recent readings estimates warming rate and displays `Unsafe in X min`. |
| 2 | **Tamper-evident log** | Each microSD CSV entry stores the SHA-256 hash of the previous entry. Any edit breaks the chain and displays `LOG TAMPERED!`. |
| 3 | **NFC ID-card access** | Servo latch stays `LOCKED` and unlocks only for a registered NFC card. Staff identity is read directly from the card UID. |
| 4 | **Forced-entry alarm** | Opening the door while locked triggers the red LED ring, sounds the buzzer, shows `FORCED ENTRY!`, and logs `FORCED_OPEN` / `UNAUTHORIZED_OPEN`. |
| 5 | **Real-time clock** | DS1307 RTC keeps accurate dates and times through power cuts. |
| 6 | **Power-cut awareness** | Automatically transitions status from `Power: MAINS` to `Power: BATTERY` when mains power drops. |
| 7 | **At-a-glance status** | WS2812 LED ring (`green` = safe, `amber` = warming, `red` = critical) with separate `TOO HOT!` and `TOO COLD!` (freeze-risk) alerts. |

### Hardware & Retail Cost Breakdown

| Component | Job | Retail Price (USD) |
| :--- | :--- | ---: |
| DFRobot FireBeetle 2 ESP32-E | Main controller | $8.90 |
| Gravity DS18B20 temperature sensor | Vial temperature probe | $5.90 |
| 2.8 in TFT display (ILI9341) | Local status & countdown screen | $24.90 |
| Gravity DS1307 real-time clock | Date and time | $4.40 |
| MicroSD card module | Hash-chained log storage | $5.20 |
| WS2812 RGB LED ring | Green / amber / red status | $11.90 |
| Gravity Digital Buzzer | Audible alarm | $1.90 |
| Gravity Digital Magnetic Sensor | Door open / closed detection | $2.90 |
| Gravity NFC module (PN532) | Staff ID-card reader | $29.90 |
| 9g micro servo | Door latch actuator | $3.50 |
| **Total** | | **$99.40** |

*Additional passive parts: slide switch (simulates mains), 4.7 kΩ resistor, 10 kΩ resistor, jumper wires, breadboard, and batteries.*
*(An earlier retail BOM snapshot cited in the slide deck totaled `$96.90` / `~₹9,010` at ~₹93/USD.)*

### Wiring Reference

Power rails: board **`3V3`** → breadboard red (`+`) rail, board **`GND`** → blue (`-`) rail. Every module's `VCC` connects to `+` and `GND` connects to `-`.

| ESP32 GPIO | Connects To |
| :--- | :--- |
| **`18`** | SPI clock: TFT `SCK` and SD `SCK` |
| **`23`** | SPI data out: TFT `MOSI` and SD `DI` |
| **`19`** | SPI data in: SD `DO` (and TFT `MISO` if present) |
| **`15`** | TFT `CS` |
| **`2`** | TFT `DC` |
| **`3V3` rail** | TFT `RESET` (no GPIO pin required) |
| **`25`** | SD card `CS` |
| **`21`** | I2C `SDA`: DS1307 `SDA` and PN532 `SDA` |
| **`22`** | I2C `SCL`: DS1307 `SCL` and PN532 `SCL` |
| **`4`** | DS18B20 `DQ`, with **4.7 kΩ pull-up resistor** to `3V3` rail |
| **`13`** | LED ring `SIG` |
| **`14`** | Buzzer signal |
| **`16`** | Door sensor `D` |
| **`17`** | Slide switch (other leg to `3V3`), with **10 kΩ pull-down resistor** to `GND` rail |
| **`26`** | Servo signal |

**Wiring notes:**
- Set the PN532 NFC module to **I2C** mode. Its header pins run `GND, VCC, SDA, SCL` (left to right).
- DS1307 (`0x68`) and PN532 (`0x24`) share the I2C bus on GPIOs `21`/`22`.
- Leave LED ring `NC` and SD card `CD` unconnected.

### How to Run the Simulation

1. Open the Cold_Trust project in **Velxio** with board **`FireBeetle 2 ESP32-E`** and language **`Arduino`**.
2. Delete any old `LOG.CSV` from the microSD card workspace to start with a clean hash chain.
3. Set the **door sensor to closed**, the **slide switch to on** (mains), and the **DS18B20 probe to 5 °C**.
4. Press **Run** and open the **serial monitor** at **`115200` baud**.
5. Wait ~30 seconds. Confirm the screen reads `SAFE`, `Stable`, `Door: LOCKED`, `Power: MAINS`, and `Log verified OK`.

Expected startup messages in serial output: `device at 0x68` (RTC), `device at 0x24` (NFC), `RTC ok`, `SD ok`, `Probes found: 1`.

### Operating Guide & Serial Commands

**Simulator controls:**
- **Temperature:** Click the DS18B20 probe and adjust the **Temperature** slider.
- **Door:** Click the magnetic sensor to toggle open / closed.
- **Mains power:** Click the slide switch to toggle `1` (mains) / `0` (battery).
- **ID card:** Click the NFC module, choose a **Card UID**, and click **Place / remove card** (remove before tapping again).

**Serial monitor commands (115200 baud):**

| Command | Action |
| :--- | :--- |
| `card 1` / `card 2` / `card 3` | Simulate tapping a registered staff ID card (backup for NFC tap) |
| `showlog` | Print the full SD log with timestamps |
| `verify` | Re-verify the entire SHA-256 hash chain and print the result |
| `scan` | List detected I2C addresses (`0x24` NFC, `0x68` RTC) |
| `settime YYYY-MM-DD HH:MM:SS` | Set the RTC date and time (e.g., `settime 2026-11-29 14:30:00`) |

**Screen & indicator reference:**
- **Display:** Top right shows RTC date/time; main lines show `Vial: X.X C`, access prompt (`Tap ID card to open`, `Welcome <name>`, `In use: <name>`, `Card not registered`, or `FORCED ENTRY!`), state (`SAFE`, `WARMING`, `CRITICAL`, `TOO HOT!`, or `TOO COLD!`), countdown (`Unsafe in X min`, `Stable`, `Vaccines UNSAFE`, or `Freeze risk!`), `Power`, `Door`, and bottom integrity line (`Log verified OK` / `LOG TAMPERED!`, re-checked every 10 s and on every door event).
- **LED ring:** Green = safe & stable; Amber = warming; Red = out of range, <15 min remaining, or forced entry.
- **Buzzer:** Beeps in any red state.

### Step-by-Step Demo Walkthrough

1. **Normal state:** Green ring, `Door: LOCKED`, `Log verified OK`.
2. **Prediction:** Raise the probe by `0.5 °C` every ~6 s (`5.0 → 5.5 → 6.0 → 6.5 → 7.0`). After ~25 s, the ring turns amber and `Unsafe in X min` appears. Below 15 min remaining, the ring turns red and the buzzer sounds. Return to `5 °C`.
3. **Authorized access:** Send `card 1` (or tap the card). The latch unlocks and displays `Welcome Nurse Asha`. Within 15 s, open and close the door; the latch relocks.
4. **Forced entry:** Without tapping a card, open the door. The ring turns red, the buzzer sounds, and an unauthorized/forced-open event is logged. Close the door.
5. **Power cut:** Switch the slide switch off → display switches to `Power: BATTERY`. Switch back on.
6. **Inspect log:** Send `showlog` to view timestamped entries.
7. **Tamper test:** Download `LOG.CSV`, edit one digit, upload it back, and re-run → display reports `LOG TAMPERED!`.

### Configuration Settings

Key constants at the top of the firmware:

| Setting | Default | Meaning |
| :--- | :--- | :--- |
| `TFT_ROTATION` | `2` | Display orientation (`0`–`3`) |
| `DOOR_OPEN_LEVEL` | `LOW` | Flip to `HIGH` if door open/closed states are inverted |
| `RING_LEDS` | `32` | Number of WS2812 LEDs on the ring |
| `SAFE_MAX` / `SAFE_MIN` | `8.0` / `2.0` | Safe vaccine storage range (`°C`) |
| `AUTH_WINDOW_MS` | `15000` | Latch unlock window after a valid card tap (`ms`) |
| `DEMO_TIME_SCALE` | `60.0` | Accelerates warming for demos (**set to `1.0` on real hardware**) |
| `LOG_POWER_EVENTS` | `false` | Log mains loss/restoration events to the SD card |
| `STAFF` / `STAFF_UID` | 3 entries | Registered staff names and corresponding card UIDs |

To register a new card: tap it, copy the `Card UID: <number>` printed on serial, and add it to `STAFF_UID` alongside the worker's name.

### Troubleshooting

| Issue | Fix |
| :--- | :--- |
| `SD NOT FOUND` | Check SD wiring: `DO → 19`, `DI → 23`, `SCK → 18`, `CS → 25`, `VCC → 3V3`, `GND → GND`. |
| `RTC NOT FOUND` | Check DS1307 `SDA → 21`, `SCL → 22`, and power rails. |
| `NFC NOT FOUND` | Run `scan` to confirm `0x24` is visible. If simulated NFC doesn't respond, use `card 1`. |
| Screen inverted / mirrored | Change `TFT_ROTATION` (`0`–`3`). |
| Door reads `OPEN` when closed | Toggle `DOOR_OPEN_LEVEL` between `LOW` and `HIGH`. |
| No countdown shown | Wait ~25 s at a steady temperature, then step upward (needs 8 readings). |
| Wrong timestamp | Run `settime YYYY-MM-DD HH:MM:SS`. |
| Unexpected lines in log | Delete old `LOG.CSV` and restart. |
| Red `Invalid IO 255` on boot | Harmless warning emitted by the NFC library. |

---

## Part B: Insulated Vial Holder

Designed to protect a single vaccine vial in the health worker's hand between households while leaving the Vaccine Vial Monitor (VVM) label continuously visible.

![Insulated vial holder cross-section](assets/vial_holder_diagram.png)

1. **White reflective shell** — reflects sunlight to limit radiative heating
2. **Foam insulation (10–15 mm)** — slows conductive heat gain
3. **Cooling ring (ice or PCM)** — absorbs incoming heat at a steady temperature
4. **Foil liner** — distributes cold evenly around the vial
5. **Snug vial seat with side window** — keeps the VVM label readable without altering the vial
6. **Insulated cap with gasket** — seals the neck against warm air

See [`docs/VIAL_HOLDER_DESIGN.md`](docs/VIAL_HOLDER_DESIGN.md) for full thermal notes and prototype costing.

---

## Tamper-Evident Log Format & Verifier Tool

Each row in `LOG.CSV` follows:

```text
time,vial_temp,door,power,event,staff,previous_hash,hash
```

where `hash = SHA-256(previous_hash + "|" + fields)` and the genesis `previous_hash` is 64 zeros.

Three real sample logs captured from simulation runs are included in [`data/sample_logs/`](data/sample_logs/):
- `demo_verified_access.csv` — 4-entry access-control run (`Nurse Asha` authorized open/close + `UNAUTHORIZED_OPEN` / close), **verified OK**
- `extended_monitoring_run.csv` — 76-entry extended run (`BOOT`, `READING`, `DOOR_OPEN`, `DOOR_CLOSED`, `POWER_LOST`, `POWER_RESTORED`), **verified OK**
- `tampered_example.csv` — single-digit edit (`3.5` → `2.5` on line 1) of `demo_verified_access.csv` to demonstrate detection

Verify any log offline with Python 3 (zero external dependencies):

```bash
python tools/verify_log.py data/sample_logs/demo_verified_access.csv -v
python tools/verify_log.py data/sample_logs/extended_monitoring_run.csv
python tools/verify_log.py data/sample_logs/tampered_example.csv
```

Sample output on the tampered file:

```text
LOG TAMPERED at line 1: entry hash mismatch.
  Entry:    2026-11-29 04:10:06,2.5,OPEN,MAINS,DOOR_OPEN,Nurse Asha
  Expected: aea371084dfde3c68dc74f66423b064a7ade46f01768783727025940fb73aa87
  Recorded: 397f6e8f6d245794bb162ba72ff4ad09de47e5d307ca5a164080d23e0d462a69
```

*(Note: Even opening and re-saving `LOG.CSV` in a spreadsheet app that rewrites `5.0` as `5` breaks the hash chain.)*

---

## Validation Plan & Current Status

![Validation plan](assets/validation_plan.png)

- **Done:** Part A monitor verified end-to-end in Velxio simulation (predictive countdown, NFC/card access control, unauthorized-open alarm, battery awareness, and SHA-256 tamper verification).
- **Next:** Fabricate the physical monitor and 3D-printed vial holder, run bare-vs-holder tests at up to **43 °C** ambient (pre-chilled to 5 °C, logged every minute, 3+ repeats), compare **predicted vs. actual minutes to 8 °C**, and publish measured temperature-vs-time graphs.

---

## Affordability & Cost Comparison

![Cost comparison chart](assets/cost_comparison.png)

- **₹110–₹285** estimated prototype cost to make one insulated vial holder.
- **~₹3 per use** (a ₹300 holder reused 100 times).
- **~₹9,010–₹9,240** retail parts for the Cold_Trust monitor (`$96.90`–`$99.40`), comparable to a single-purpose fridge temperature logger while adding predictive alerts, access control, and tamper-evident logging.
- *Benchmark prices: UNICEF Supply Catalogue indicative values converted at ~₹93/USD. Holder cost is a prototype estimate.*

---

## Limitations & Production Hardening

- **Simulator constraints:** Because the virtual door sensor is manually toggled, the latch servo illustrates locking while opening in the locked state is treated as forced entry. Serial `card 1` serves as a fallback for simulated NFC taps, and `DEMO_TIME_SCALE` (`60.0`) accelerates warming during demos.
- **Tamper-evident vs. tamper-proof:** Someone with full write access to the microSD card could recompute the entire chain from scratch. For field deployment, add an HMAC secret and mirror hashes/entries over Wi-Fi to an external server.
- **Thermal buffer & power:** Place the real DS18B20 probe in a glycol/water buffer bottle, power the board from a 3.7 V lithium battery with dedicated mains sensing, give the servo its own 5 V rail with a manual emergency release, and calibrate probes against a reference thermometer.

---

## Repository Structure

```text
COLD_TRUST/
├── assets/
│   ├── cost_comparison.png          # Cost benchmark chart
│   ├── monitor_architecture.png     # Part A block diagram
│   ├── overview_banner.png          # Project hero banner
│   ├── problem_gap.png              # Last-meter cold-chain gap visual
│   ├── scientific_principles.png    # Thermal, prediction & hashing equations
│   ├── system_overview.png          # Two-part system overview
│   ├── validation_plan.png          # Bare-vs-holder bench test protocol
│   └── vial_holder_diagram.png      # Part B insulated holder cross-section
├── data/
│   └── sample_logs/
│       ├── demo_verified_access.csv
│       ├── extended_monitoring_run.csv
│       └── tampered_example.csv
├── demo/
│   └── cold_trust_demo.mp4          # Simulation walkthrough video
├── docs/
│   ├── Cold_Trust_Presentation.pdf  # Complete 12-slide presentation
│   ├── SYSTEM_ARCHITECTURE.md       # Pinout, BOM & hardening guide
│   └── VIAL_HOLDER_DESIGN.md        # Thermal layers & validation protocol
├── tools/
│   └── verify_log.py                # Standalone SHA-256 chain verifier
├── .gitignore
├── LICENSE                          # MIT License
└── README.md
```

---

## References

1. Murhekar MV et al. *Frequent exposure to suboptimal temperatures in the vaccine cold chain in India: temperature monitoring in 10 states.* Bull World Health Organ 2013;91:906-913.
2. World Health Organization (WHO). *Immunization in Practice (2015), Module 2: The Vaccine Cold Chain.*
3. CDC Stacks, document `119983` — Vaccine storage temperature monitoring simulation.
4. PubMed Central `PMC3385236` — Vaccine vial monitors and oral polio vaccine (OPV) handling.
5. WHO PQS `E004` — Vaccine carrier performance specification.
6. UNICEF Supply Catalogue — Indicative cold-chain equipment prices (`supply.unicef.org`).

---

## Credits & License

- Built and tested in [Velxio](https://velxio.dev) on a **DFRobot FireBeetle 2 ESP32-E**.
- AI tools (Claude) assisted with wiring advice, code generation, debugging, and documentation wording; design choices, testing, and validation planning were performed by the author.
- Released under the [MIT License](LICENSE).
