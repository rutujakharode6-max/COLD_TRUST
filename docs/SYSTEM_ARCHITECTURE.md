# Cold_Trust System Architecture & Hardware Reference

This document details **Part A** of Cold_Trust: the smart vaccine-fridge monitor built and verified end-to-end in [Velxio](https://velxio.dev) on a **DFRobot FireBeetle 2 ESP32-E**.

![Part A Architecture](../assets/monitor_architecture.png)

## 1. Signal Flow

1. **Sensing (Inputs)**
   - **Vial temperature (`DS18B20`, GPIO 4):** Digital 1-Wire probe with a 4.7 kΩ pull-up resistor to 3.3 V. Reads vaccine vial temperature continuously and rejects sensor fault values (`-127 °C`).
   - **Door magnetic sensor (GPIO 16):** Detects door open/closed state. Opening the door while the latch is locked triggers an immediate `FORCED_OPEN` / `UNAUTHORIZED_OPEN` alarm and log entry.
   - **NFC ID-card reader (`PN532`, I2C `0x24`):** Authenticates registered health workers before unlocking the latch. The worker's name is derived strictly from the card UID rather than manual text entry.
   - **Real-time clock (`DS1307`, I2C `0x68`):** Preserves accurate timestamps across power outages.
   - **Mains power monitor (GPIO 17):** Slide switch in simulation (with 10 kΩ pull-down resistor to GND); switches status between `MAINS` and `BATTERY`.

2. **Processing (`ESP32` — FireBeetle 2 ESP32-E)**
   - **Spoilage prediction:** Maintains a rolling window of recent readings (8+ samples) and fits a linear trend line to estimate warming rate (`slope`, °C/min) and remaining safe time:
     ```
     t_remaining = (8.0 - T_current) / slope
     ```
   - **Access control state machine:** Keeps the latch locked by default, unlocks for `AUTH_WINDOW_MS` (default `15000 ms`) upon a valid card tap, logs opening/closing with the authenticated worker's name, and flags unauthorized openings immediately.
   - **Tamper-evident logging:** Appends CSV records to microSD, linking each row to the previous row with SHA-256:
     ```
     h(n) = SHA-256(h(n-1) + "|" + entry_n)
     ```
     Re-verifies the entire chain every 10 seconds and on every door event.

3. **Outputs & Local Alerting**
   - **2.8 in TFT Display (`ILI9341`, SPI):** Shows timestamp, vial temperature, access status, big status word (`SAFE`, `WARMING`, `CRITICAL`, `TOO HOT!`, `TOO COLD!`), countdown (`Unsafe in X min`), power source, door state, and log integrity (`Log verified OK` / `LOG TAMPERED!`).
   - **WS2812 RGB LED Ring (GPIO 13):**
     - **Green:** Safe (2–8 °C) and stable
     - **Amber:** Warming trend detected
     - **Red:** Critical (<15 min left), out of range, or forced entry
   - **Buzzer (GPIO 14):** Audible alarm in any red state.
   - **9g Micro Servo (GPIO 26):** Door latch actuator.
   - **MicroSD Card Module (SPI, CS GPIO 25):** Stores `LOG.CSV`.

## 2. Complete Pinout Mapping

Power rails: board **3V3** → breadboard red (`+`) rail; board **GND** → breadboard blue (`-`) rail. Connect every module's `VCC` to `+` and `GND` to `-`.

| ESP32 GPIO | Connected Peripheral & Pin | Bus / Notes |
| :--- | :--- | :--- |
| `18` | TFT `SCK`, MicroSD `SCK` | Shared SPI Clock |
| `23` | TFT `MOSI`, MicroSD `DI` | Shared SPI Data Out |
| `19` | MicroSD `DO` (and TFT `MISO` if present) | Shared SPI Data In |
| `15` | TFT `CS` | Display Chip Select |
| `2` | TFT `DC` | Display Data/Command |
| `3V3` | TFT `RESET` | Tied high to 3.3 V rail |
| `25` | MicroSD `CS` | Storage Chip Select |
| `21` | DS1307 `SDA`, PN532 `SDA` | Shared I2C Data (`0x68`, `0x24`) |
| `22` | DS1307 `SCL`, PN532 `SCL` | Shared I2C Clock |
| `4` | DS18B20 `DQ` | 1-Wire with **4.7 kΩ** pull-up to 3.3 V |
| `13` | WS2812 LED Ring `SIG` | Leave `NC` pin unconnected |
| `14` | Gravity Digital Buzzer `SIG` | Alarm output |
| `16` | Door Magnetic Sensor `D` | Door state input |
| `17` | Mains Slide Switch | Other leg to 3.3 V; **10 kΩ** pull-down to GND |
| `26` | 9g Micro Servo `SIG` | Door latch actuator |

> **Note:** Set the Gravity PN532 NFC module switch to **I2C** mode. Its header pins run `GND, VCC, SDA, SCL` left-to-right. Leave the microSD `CD` pin unconnected.

## 3. Bill of Materials (Retail Estimate)

| Component | Purpose | Retail Price (USD) |
| :--- | :--- | ---: |
| DFRobot FireBeetle 2 ESP32-E | Main microcontroller | $8.90 |
| Gravity DS18B20 Temperature Sensor | Vial temperature probe | $5.90 |
| 2.8 in TFT Display (ILI9341) | Local status & countdown screen | $24.90 |
| Gravity DS1307 Real-Time Clock | Battery-backed timestamps | $4.40 |
| MicroSD Card Module | Hash-chained log storage | $5.20 |
| WS2812 RGB LED Ring | At-a-glance visual status | $11.90 |
| Gravity Digital Buzzer | Audible alarm | $1.90 |
| Gravity Digital Magnetic Sensor | Door open/closed sensing | $2.90 |
| Gravity NFC Module (PN532) | Staff ID-card authentication | $29.90 |
| 9g Micro Servo | Door latch mechanism | $3.50 |
| **Total (active modules)** | | **$99.40** |

*Passive parts (not priced above): slide switch, 4.7 kΩ resistor, 10 kΩ resistor, jumper wires, breadboard, and battery pack.*

*Note: An earlier bill-of-materials snapshot referenced in the slide deck totaled **$96.90 (~₹9,010)** before minor component pricing updates.*

## 4. Production Hardening Roadmap

When transitioning from Velxio simulation to a clinic-ready hardware bench build:

- Submerge the DS18B20 probe inside a small **glycol or water thermal buffer bottle** so readings track vaccine liquid temperature rather than brief air drafts.
- Power from a **3.7 V Li-ion/LiPo battery** in the FireBeetle's battery socket with dedicated mains-loss sensing.
- Power the **door latch servo from an independent 5 V rail**, and include a **mechanical emergency override** for clinic staff.
- Set `DEMO_TIME_SCALE` from `60.0` back to **`1.0`** for real-time warming rates.
- Upgrade NFC cards to cryptographically authenticated credentials (e.g., DESFire) with optional PIN fallback.
- Add an **HMAC secret** and periodic **Wi-Fi cloud mirroring** so an attacker with physical access to the SD card cannot rewrite the entire hash chain undetected.
- Calibrate each probe against a traceable reference thermometer.
