# Hardware Chipset Offload Matrix (Smartphones, Vehicles & Street IoT)

> **Purpose:** Maps real-world wireless, cellular/NTN, UWB, sensor-hub, security, automotive TCU, and micromobility IoT silicon found in everyday devices to **how Beacon84 can utilize their existing capabilities via software/OS/firmware updates — zero new consumer hardware required.**

---

## 1. Smartphone Wi-Fi + Bluetooth Combo Chips (Mesh Backbone)

| Chipset Family & Models | Common Devices | Key Hardware Capabilities | How Beacon84 Uses It |
| :--- | :--- | :--- | :--- |
| **Qualcomm FastConnect** (`WCN3990`, `6200`, `6700`, `6900`, `7800`, `7900`) | Xiaomi, Redmi Note Pro, Poco, Samsung S Ultra (Snapdragon), OnePlus, Nothing | BT 5.1–6.0, **LE Coded PHY (`S=8`)**, Extended Adv. (`255B`), **Wi-Fi Aware (NAN R3)**, BT 6.0 Channel Sounding (`7900`) | `Coded PHY S=8` adds Forward Error Correction (+12 dB link budget, ~4× open-air range, improved concrete leakage). Hardware **`ScanFilter` offload** filters `0xAE60` UUIDs inside controller RAM while the AP sleeps. |
| **Broadcom** (`BCM4375`, `BCM4389`, `BCM4398`, `BCM4390`) | Samsung Galaxy S21–S25, Google Pixel 6–9, iPhone 11–16* | Tri-band / **SDB (Simultaneous Dual-Band)**, dedicated background scan core, LE Coded PHY, Wi-Fi Aware; `BCM4390` adds **802.15.4 Thread** | SDB enables concurrent scanning/bridging without dropping radio links. *(Note: iOS restricts background CoreBluetooth Extended Adv. & Wi-Fi Aware to 3rd-party apps.)* |
| **MediaTek CONNSYS Mid/High** (`MT6635`, `MT6639` / Filogic) | Dimensity-based Xiaomi/Redmi, Samsung A34/A54/A55, Oppo, Vivo, Helio G99 | BT 5.2–5.4, LE Coded PHY, Extended Adv., Wi-Fi Aware certified | Participates natively in single-frame **84-byte Extended Advertising** + `PHY_LE_CODED` relay chains. |
| **Budget / Entry Combo Chips** (`MediaTek MT6631` + Helio G35/G85, **Unisoc `T606 / T616`**, Exynos 850) | Redmi 9C/10C/12C, Samsung A03/A04/A12/A13, Tecno, Infinix, Realme C | Marketed as BT 5.0, but **Extended Adv. & Coded PHY are frequently disabled** in HCI firmware (31B legacy cap) | **Software Fallback (`4 × 21B` Legacy Fragmentation):** Splits the 84-byte frame into 4 sequenced 21-byte legacy BLE 4.2 chunks so budget phones still inject full SOS + GPS envelopes. |

---

## 2. Cellular Baseband & 3GPP Rel-17 NTN Satellite Modems

| Chipset Family | Notable Models | Beacon84 Role & Honest Deployment Boundary |
| :--- | :--- | :--- |
| **Qualcomm Snapdragon** `X55 / X60 / X65 / X70` | Global 5G Android phones | **OS Radio Diet** (Level 2/3 OS/OEM only): throttles redundant `RACH/RRC` storms on leaf devices via `eDRX` / `MODIFY_PHONE_STATE` while preserving `112`/`911` voice. |
| **Qualcomm Snapdragon** **`X75 / X80`** | 2024–2026 Flagships | Hardware **3GPP Rel-17/18 NTN** support. Phase-3 OS-only fallback for outdoor gateways when 100% of terrestrial towers fail (not open to arbitrary 3rd-party HTTP batching today). |
| **Samsung Exynos Modem** `5123 / 5300 /` **`5400`** | Galaxy S24 (select regions), Pixel 9 series | `5400` supports **Skylo-certified** two-way `NB-IoT NTN` & `NR-NTN` for ultra-low-bandwidth emergency SOS bursts. |
| **MediaTek** `Helio M70 / M80` + **`MT6825`** | Dimensity flagships & satellite modules | Sub-6/mmWave baseband + standalone 3GPP NTN satellite transceiver path. |

---

## 3. Ultra-Wideband (UWB) Chips (Sub-Meter Rubble Pinpointing)

| Chipset Family | Devices | Beacon84 Two-Stage Rescue Flow |
| :--- | :--- | :--- |
| **NXP Trimension** `SR100T / SR200T` | Samsung S21+ / Ultra – S25 Ultra, Z Fold, Xiaomi Mix/Ultra | Stage 1: `BLE Coded PHY` (`2.4 GHz`) captures the SOS packet from 45–185m. Stage 2: When rescue teams stand on the rubble pile, `UWB` (`6.5–9 GHz` Impulse Radio ToF/AoA) narrows victim location to **±10–20 cm** depth/bearing. |
| **Qorvo** `DW3000 / QM35725` | Google Pixel 6 Pro – Pixel 9 Pro | Same FiRa-compliant secure ranging profile for rescue localization. |
| **Apple** `U1 / U2` | iPhone 11 – iPhone 16 series | Hardware capable; requires OS-level emergency API cooperation. |

---

## 4. Low-Power Sensor Hubs & MEMS Chips (~1–2 mW Trigger + Floor Depth)

- **Context Hub Co-Processors (`CHRE`):** Qualcomm **Hexagon Sensing Hub (`SSC`)**, Google Tensor **`AOC`**, MediaTek **`SCP`**, Apple **`AOP`**. Enable always-on seismic `P`/`S`-wave detection at ~1–2 mW without waking the high-power application CPU.
- **MEMS IMU + Barometer:** Bosch `BMI260 / BMI323`, STMicro `LSM6DSO / LSM6DSV` + Bosch **`BMP390 / BMP581` barometer** (measures ±0.5 m relative altitude delta before vs. after collapse to estimate trapped floor level).

---

## 5. Hardware Security Enclaves (Anti-Sybil / Anti-Spoof)

- **Google `Titan M2`**, **Samsung `Knox Vault`**, **Qualcomm `SPU`**, **ARM `TrustZone TEE`**, **Apple `Secure Enclave`**.
- Sign gateway batches with hardware-backed attestation (`KeyMint` / `Play Integrity`) so malicious devices cannot flood rescue maps with forged SOS packets, while preserving sender anonymity via rotating `ephemeral_sender_id`.

---

## 6. Parked Connected Vehicles (Primary Street-Level Gateway)

**Parked cars sit outdoors directly outside apartment blocks with massive batteries and mandatory cellular modems**, making them ideal primary street-level gateways during grid blackouts:

| Automotive Subsystem | Representative Chips | Beacon84 Advantage & Regulatory Note |
| :--- | :--- | :--- |
| **TCU / T-Box (`112 eCall`)** | **Qualcomm `SA415M / SA515M / SA525M`**, Continental / Bosch TCU | Mandatory in EU & Turkey (post-2018). Uses **external roof shark-fin MIMO antenna** (`+6..+12 dB`, modeled conservatively as `+18%` tower reach) and independent backup battery. Uses **localized domestic eUICC** profiles (BTK rules prohibit permanent roaming in Turkey). |
| **Parked Digital Key (`BLE + UWB`)** | **NXP `Trimension NCJ29D6` + `KW45` BLE MCU**, TI `CC2642R-Q1` | CCC Digital Key cars already stay in **microamp BLE listening mode while parked**—ideal for waking up on `0xAE60` emergency beacons without draining the `12V (600–960 Wh)` or `EV (50–88 kWh)` battery. |
| **V2V Street Chain (`C-V2X`)** | `5.9 GHz PC5 Sidelink` on modern SDV / AAOS platforms | Enables `300–800 m` vehicle-to-vehicle relay chains along avenues even during total cellular outage. |

---

## 7. Battery-Backed Street IoT (Secondary Outdoor Relay)

| Category | Representative Silicon | Power & Link Profile |
| :--- | :--- | :--- |
| **Shared E-Scooter Fleets** | **Nordic `nRF52840` (BLE 5.0)** + **Quectel `BG95 / BG77` (LTE-M / NB-IoT)** | Already listen on BLE 24/7 for rider unlocks; carry **`350–550 Wh` lithium packs**; `LTE-M / NB-IoT` penetrates deeper into congested/weak cells than standard voice/LTE. |
| **Solar Municipal Poles / Sensors** | Low-power MCU + `LTE-M` / `BLE` / optional `LoRa` | Grid-independent outdoor relay anchors for parks, transit stops, and intersections. |
| **Mains-Dependent Devices (Out of Scope)** | AC-powered home appliances & routers | Require continuous utility/UPS power; out of scope for battery-autonomous outdoor mesh operation. |
