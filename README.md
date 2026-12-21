<p align="center">
  <img src="assets/beacon84-logo.svg" alt="Beacon84 — Zero-Trust 84-Byte Emergency Mesh Protocol" width="540" />
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-Apache--2.0-blue.svg" alt="License: Apache-2.0" /></a>
  <a href="docs/RFC_BEACON84_ARCHITECTURE_EN.md"><img src="https://img.shields.io/badge/Type-Open%20Architecture%20%26%20RFC-0e7490.svg" alt="Type: Open Architecture & RFC" /></a>
  <a href="docs/WIRE_PROTOCOL_84B_SPEC.md"><img src="https://img.shields.io/badge/Wire%20Protocol-84--Byte%20v2%20E2EE-15803d.svg" alt="Wire Protocol: 84-Byte v2 E2EE" /></a>
  <a href="docs/HARDWARE_CHIPSET_OFFLOAD_MATRIX.md"><img src="https://img.shields.io/badge/Hardware-Chipset%20Offload%20Matrix-b45309.svg" alt="Hardware Matrix: Phones, Vehicles & IoT" /></a>
  <a href="CONTRIBUTING.md"><img src="https://img.shields.io/badge/Contributions-Welcome-7e22ce.svg" alt="Contributions: Welcome" /></a>
</p>

> **An open, zero-hardware emergency mesh protocol** turning everyday smartphones, **parked connected vehicles (`112 eCall / TCU`)**, and **battery-backed street IoT (shared e-scooters & solar municipal nodes)** into a self-healing, zero-trust emergency network during post-earthquake cellular collapse.

**Quick Navigation:** [English Overview](#1-why-networks-collapse-in-the-golden-72-hours) · [Architecture RFC (EN)](docs/RFC_BEACON84_ARCHITECTURE_EN.md) · [Chipset Matrix (EN/TR)](docs/HARDWARE_CHIPSET_OFFLOAD_MATRIX.md) · [84-Byte Wire Spec](docs/WIRE_PROTOCOL_84B_SPEC.md) · [Test Vectors](test-vectors/beacon84_v2_vectors.json) · [Türkçe Özet](#6-turkce-proje-ozeti-ve-acik-cagri) · [Türkçe Detaylı Rehber](docs/CONCEPT_AND_ARCHITECTURE_TR.md) · [Contribute](CONTRIBUTING.md)

---

## 1. Why Networks Collapse in the Golden 72 Hours

After major earthquakes, mobile networks rarely fail solely because cell towers collapse:

1. **Control-Plane Signaling Storms (`RACH / RRC` Collapse):** Surviving towers exhaust their random-access (`RACH`) and radio-resource-control (`RRC`) signaling slots when millions of phones retry voice calls and check-ins simultaneously—even though each urgent payload ("I am trapped / GPS / status") is under 100 bytes.
   - **2019 Istanbul Silivri M5.8:** **0 collapsed towers**, yet pure signaling congestion caused outages of ~27 h (TT Mobil), ~1.75 h (Vodafone), and ~1.25 h (Turkcell).
   - **Feb 6, 2023 Turkey Earthquakes:** Out of 8,900 regional base stations reported by BTK/m-TOD, 2,451 went offline (**72.5% physically standing**); power/generator exhaustion and backhaul cuts drove most outages (exceeding 50% in core provinces such as Hatay and Kahramanmaraş).
   - **2011 Tohoku & 2024 Noto (Japan):** Severe power and backhaul losses (29,000 and 839 stations respectively; Noto epicenter coverage fell to ~30%).
2. **"Zombie Towers" (RF Up, Backhaul Dead):** Battery-backed towers with severed fiber still broadcast strong RF bars. Phones keep camping on and retrying unreachable sites instead of seeking alternate exits.
3. **Asymmetric Carrier Survival:** Competing carriers use independent fiber rings and backup power. One operator can be dark on a street while another operator remains live nearby.

Medical disaster literature (WHO, FEMA, UN INSARAG, **Macintyre et al., 2006**) underscores why the **first 24–72 hours** matter most: ~85–90% of live rescues during the initial window are carried out by nearby neighbors before external teams arrive.

---

## 2. The Core Idea: Beacon84 in Six Pillars

1. **OS Cellular Radio Diet (Level 2/3 Only):** After a verified high-magnitude seismic trigger, OS/Play Services/OEM firmware throttles redundant cellular reconnection storms on leaf devices (keeping native `112`/`911` emergency voice untouched) and shifts check-ins onto short-range `BLE 5.0 Coded PHY` / `Wi-Fi Aware`. *(Honest boundary: a standard Level 1 Play Store APK cannot suppress baseband RRC storms.)*
2. **20-Byte End-to-End Liveness Probe:** Candidate gateways (phones, vehicles, and street IoT alike) test *true cloud reachability*, not just RF signal bars, eliminating fiber-cut "zombie towers".
3. **Score-Based Super-Node Election & Street Priority:** One optimal node per local cluster becomes the active **Gateway** (`score S`), prioritizing outdoor battery-rich **parked connected vehicles (`VEHICLE_TCU`)** and **shared e-scooter / solar street IoT (`STREET_IOT`)** over civilian phone batteries while strong neighbors remain silent `Standby` hot-backups.
4. **Cross-Carrier, Concrete-Aware Relaying & Phase-3 Satellite NTN:** Indoor/rubble phones escape through reinforced concrete using short hops (`45–65m` BLE escape radius) to street-level vehicles/IoT or outdoor phones on *any* surviving carrier (BTK-compliant domestic eUICC). Instead of **35 separate RRC setups**, the gateway sends `35 × 84 B ≈ 2.9 KB` over **1 RRC session**.
5. **Zero-Trust 84-Byte v2 Encrypt-then-MAC Envelope:** Coordinates and medical notes are encrypted *before* leaving the sender's phone. Relays (phones, cars, or scooters) see no plaintext yet can safely increment the unauthenticated `hop_count` nibble (`raw[9] & 0x0F`). Full layout: [`docs/WIRE_PROTOCOL_84B_SPEC.md`](docs/WIRE_PROTOCOL_84B_SPEC.md). On budget BLE 4.2 chipsets (`MT6631`, `Unisoc`), the frame splits via **`4 × 21B` legacy fragmentation**.
6. **Auto-Failover & DTN Rescue Islands:** If a phone gateway drops below `18%` battery or goes offline, a nearby `Standby` promotes automatically. Isolated rubble clusters cache encrypted envelopes (`Store-and-Forward DTN`) until a passing rescuer, vehicle, or drone sweeps them into a live mesh.

```mermaid
flowchart TD
    Trigger["Verified Seismic Trigger (AEAS / CellBroadcast + CHRE IMU)"] --> Probe["20-Byte End-to-End Cloud Liveness Probe"]
    Probe -->|"Outdoor Vehicle TCU Alive (Shark-Fin MIMO)"| CandVeh["Candidate Parked Vehicle (112 eCall / 12V-EV)"]
    Probe -->|"Street IoT Alive (LTE-M / NB-IoT)"| CandIoT["Candidate Street IoT (E-Scooter / Solar)"]
    Probe -->|"Phone Cell or Phase-3 Sat NTN Alive"| CandPhone["Candidate Super-Node Phone"]
    Probe -->|"No Uplink / Zombie Tower"| Leaf["Indoor/Rubble Leaf Phone (Concrete BLE 45-65m)"]

    CandVeh -->|"Priority +40 (External Antenna)"| Elect{"Gateway Election (Score S)"}
    CandIoT -->|"Priority +20 (Street Battery)"| Elect
    CandPhone -->|"Tier + RSRP + Battery"| Elect

    Elect -->|"Winner (Hop = 0)"| GW["Active Gateway Cluster Head"]
    Elect -->|"Suppressed Neighbor"| SB["Standby Hot-Backup"]

    Leaf -->|"84B E2EE (or 4x21B Legacy Frag)"| Relay["Multi-Hop Relay (Phone / Street IoT, Zero-Key)"]
    Relay --> GW
    Leaf -->|"Direct Concrete Escape"| GW

    GW -->|"Multiplexed Batch (~2.9 KB / 1 RRC)"| Backhaul["Surviving Carrier / LTE-M / Phase-3 Sat NTN"]
    Backhaul --> Cloud["Crisis Ingestion API & Rescue Dispatch Map"]
```

**Gateway Eligibility Score:**

$$S = w_{\text{veh}} \cdot I_{\text{veh}} + w_{\text{iot}} \cdot I_{\text{iot}} + 45 \cdot \text{RSRP}_{\text{norm}} + 0.35 \cdot B_{\%} + w_{\text{tier}} + w_{\text{sat}}$$

Where `w_veh = 40` (parked connected vehicle TCU with external roof shark-fin MIMO antenna `+18%` tower reach and `12V/EV` battery), `w_iot = 20` (battery-backed e-scooter / solar street IoT), `RSRP_norm` applies *only after* the 20-byte cloud probe succeeds, `B% >= 18` preserves personal phone SOS battery life, `w_tier ∈ {18, 9, 2}` reflects smartphone modem headroom, and `w_sat = 35` enables Phase-3 outdoor Satellite-NTN fallback (`8%` of flagships).

### 84-Byte v2 Wire Layout (Untrusted Hop Increment Without Keys)

```text
Offset:  0       1..8              9               10..13         14..67                 68..83
        +-------+-----------------+---------------+--------------+----------------------+------------------+
Field:  |ver|urg| ephemeral_id    | batt | hop*   | timestamp    | ciphertext_54        | auth_mac_16      |
Size:   |  1 B  |      8 B        |      1 B      |     4 B      |        54 B          |      16 B        |
        +-------+-----------------+---------------+--------------+----------------------+------------------+
Auth:   |<------------------- HMAC-SHA256 input (byte[9] masked with & 0xF0) --------->|<- truncated tag ->|
                                      *mutable by untrusted relays (0..15)
```

Cross-platform deterministic test vectors (including hop-increment & bitflip rejection): [`test-vectors/beacon84_v2_vectors.json`](test-vectors/beacon84_v2_vectors.json).

---

## 3. Prior Art & Competitive Gap Matrix

| System / Standard | Mechanism | Primary Strength | Gap Closed by Beacon84 |
| :--- | :--- | :--- | :--- |
| **3GPP ProSe / U2N Relay** (Rel-13..18) | `PC5` sidelink relay UE | Standardized public-safety telecom spec | Requires carrier-core & modem support; no cross-carrier bridging or parked vehicle/e-scooter relays |
| **`00000JAPAN`** | Carriers unlock public Wi-Fi SSID | Zero-config hotspot access | Street APs only; unencrypted; lacks QoS filtering |
| **Serval Mesh / Bridgefy** | App-level BLE / Wi-Fi Direct mesh | Field-proven off-grid messaging | Cold-start problem; cannot suppress OS RRC storms |
| **Project OWL / Meshtastic** | Dedicated solar LoRa hardware mesh | Kilometer-scale off-grid range | Requires external LoRa radios not carried by civilians |
| **Android Satellite SOS (NTN)** | Direct-to-satellite emergency flow | Works with 100% terrestrial outage | Fails indoors/under rubble; third-party HTTP batching unavailable today |
| **Beacon84 (This RFC)** | OS Radio Diet + `BLE 5 Coded PHY` + `84B E2EE` + Vehicle TCU / Street IoT | Zero extra hardware; battery-backed outdoor relays | Unifies signaling suppression, concrete-aware routing, cross-carrier bridging & DTN |

---

## 4. Unbiased Night-Quake Monte Carlo Summary (`n = 20`, `seed = 42`)

Evaluated over a `1200m × 1200m` contiguous 16-block urban neighborhood (`200` Android phones with **`65%` indoor / `35%` outdoor** night-quake distribution, concrete-attenuated BLE `45–65m` indoors vs `95–185m` outdoors, `12` parked vehicles `210m` BLE / `+18%` MIMO tower reach, `8` battery street IoT `140m` BLE, `0` home PCs, `9` towers across `3` carriers, equal RF physics & fair Baseline NTN, `4%` per-hop loss, liveness-probe RRC accounting for *all* gateways, and tick-`12` failover killing `50%` of phone GWs + `10%` of street GWs):

| Metric | Traditional Cellular (Baseline) | Beacon84 (Proposed) | Improvement |
| :--- | :---: | :---: | :---: |
| **Overall SOS / Check-in Delivery** | `31.86%` (SD `14.60`) | **`88.78%`** (SD `14.71`) | **`+56.92 pp`** (Welch `t=12.280`, Paired `t=23.442`, Wilcoxon `W=0`, `p < 0.0001`) |
| **Primary SOS Delivery** | `32.12%` | **`90.25%`** | **`+58.13 pp`** |
| **Peak Concurrent RRC / Tick** | `44.40` (SD `13.20`) | **`13.25`** (SD `2.05`) | **`-70.16%`** (Welch `t=10.431`, `p < 0.0001`) |
| **Peak Single-Tower RRC** | `21.50` | **`5.65`** | **`-73.72%`** |
| **Total RRC Attempts (30 Ticks)** | `723.75` (SD `370.88`) | **`97.40`** (incl. `26.70` probes) | **`-86.54%`** (Welch `t=7.540`, `p < 0.0001`) |
| **Tower Overload Ticks** | `14.30` | **`0.00`** | **100% eliminated** |
| **Disjoint Channel Breakdown (`249.95` pkts/run)** | Includes Sat NTN | Vehicle TCU **`121.25`** + PhoneGW **`102.65`** + Street IoT **`16.00`** + Sat **`10.05`** | Zero double count |
| **Cross-Carrier Rescued (Superset)** | `0` | **`171.10` / run** | Rescued via alternate carrier / NTN |
| **Partial Adoption (50% Mixed Fleet)** | `31.86%` | **`54.48%`** | **`+22.62 pp`** (`-28.38%` peak RRC, `-40.00%` total) |

**Street Relay Ablation (`0 → 30` nodes):** With `0` vehicles/IoT, delivery is `83.45%` and civilian phones carry `224.15` gateway packets/run. With `12 vehicles + 8 street IoT`, delivery rises to **`88.78%`** (`89.23%` at `18+12`) while offloading **`54%–59%`** of gateway battery load from civilian phones (`224.15 → 102.65 / 91.45`).

Full details: [`docs/RFC_BEACON84_ARCHITECTURE_EN.md`](docs/RFC_BEACON84_ARCHITECTURE_EN.md) · [`docs/HARDWARE_CHIPSET_OFFLOAD_MATRIX.md`](docs/HARDWARE_CHIPSET_OFFLOAD_MATRIX.md).

---

## 5. Where Others Can Reuse This Idea & Help Wanted

- **Android / AOSP & Short-Range Radio Engineers:** Benchmark `BLE 5.0 Coded PHY (S=8)` vs `4×21B` legacy fragmentation and `Wi-Fi Aware` through reinforced concrete rubble.
- **Automotive Telematics / AAOS & Micromobility Teams:** Explore emergency opt-in relay firmware for `112 eCall / TCU` modules (`SA515M/SA525M`, `NXP KW45/NCJ29D6`) and shared e-scooter fleets (`nRF52840 + Quectel BG95 LTE-M`).
- **Cryptography & Anti-Abuse Reviewers:** Audit the `84-byte` v2 `Encrypt-then-MAC` hop-masking invariant and production `X25519 + HKDF-SHA256 + AES-256-GCM` + hardware attestation profile.
- **Telecom & Disaster Researchers:** Model 3GPP `ACB` / `eDRX` baseband backoff coexistence and localized eUICC regulatory compliance.

Open an issue using our [Open Collaboration template](.github/ISSUE_TEMPLATE/open_collaboration.md) or read [`CONTRIBUTING.md`](CONTRIBUTING.md).

---

## 6. Türkçe Proje Özeti ve Açık Çağrı

**Beacon84**, yıkıcı depremler sonrasında çöken hücresel haberleşmeyi ek donanım gerektirmeden ayağa kaldırmak için tasarlanmış **açık, sıfır-güven (`84-byte`) bir acil durum mesh protokolüdür**. Yalnızca kendi bataryasına sahip mevcut dış mekan ve mobil donanımları birleştirir:

- **Akıllı Telefonlar:** Kısa menzilli `BLE 5.0 Coded PHY` / `Wi-Fi Aware` röle zinciri ve işletim sistemi düzeyinde sinyalizasyon kontrolü (`Radio Diet`, `112` sesli arama açık).
- **Park Halindeki Bağlı Araçlar (`VEHICLE_TCU`):** Zorunlu `112 eCall` hücresel modemi, tavan üstü *shark-fin* MIMO anten (`+18%` kule menzili), `12V / EV` batarya ve park halinde uyanık `BLE 5.x` dijital anahtar çipi.
- **Bataryalı Sokak IoT Cihazları (`STREET_IOT`):** Paylaşımlı e-scooter filoları (`nRF52840` BLE + `Quectel BG95/BG77` LTE-M/NB-IoT + `350–550 Wh` batarya) ve güneş panelli belediye direkleri.

### Gerçekçi Gece Depremi Bulguları (`1200m × 1200m`, `%65` bina içi, `45–65m` betonarme BLE kaçışı, `n=20`)
- **Ulaşım Oranı:** `%31.86 → %88.78` (**`+56.92 puan`**, `p < 0.0001`; Birincil SOS **`%90.25`**)
- **Tepe / Toplam RRC Yükü:** `44.40 → 13.25` (**`-%70.16`**) · `723.75 → 97.40` (**`-%86.54`**, `26.70` canlılık yoklaması dahil) · Aşırı yük adımı **`14.30 → 0.00`**
- **Kanal Dağılımı (`249.95` pkt/koşum):** Araç TCU **`121.25`** (%48.5) + Telefon GW **`102.65`** + Sokak IoT **`16.00`** + Uydu NTN **`10.05`** (sıfır çift sayım)

Ayrıntılı Türkçe rehber: [`docs/CONCEPT_AND_ARCHITECTURE_TR.md`](docs/CONCEPT_AND_ARCHITECTURE_TR.md) · Çip listesi: [`docs/HARDWARE_CHIPSET_OFFLOAD_MATRIX.md`](docs/HARDWARE_CHIPSET_OFFLOAD_MATRIX.md) · Katkı ve iş birliği için: [Open Collaboration şablonu](.github/ISSUE_TEMPLATE/open_collaboration.md).

---

## Repository Structure

```text
├── LICENSE                                      # Apache License 2.0
├── NOTICE                                       # Attribution notice (Apache-2.0 §4(d))
├── CITATION.cff                                 # Native GitHub citation metadata
├── CONTRIBUTING.md                              # How to propose improvements or collaborate
├── README.md                                    # Bilingual (EN/TR) open concept hub
├── assets/
│   └── beacon84-logo.svg                        # Beacon84 vector logo (dark/light friendly)
├── docs/
│   ├── RFC_BEACON84_ARCHITECTURE_EN.md          # Full English Engineering Design Doc / RFC
│   ├── CONCEPT_AND_ARCHITECTURE_TR.md           # Full Turkish Concept & Architecture Guide
│   ├── HARDWARE_CHIPSET_OFFLOAD_MATRIX.md       # Smartphone, Automotive & Street IoT Chip Matrix
│   └── WIRE_PROTOCOL_84B_SPEC.md                # 84-byte v2 Encrypt-then-MAC Wire Spec
├── test-vectors/
│   └── beacon84_v2_vectors.json                 # Deterministic cross-platform golden test vectors
└── .github/ISSUE_TEMPLATE/
    └── open_collaboration.md                    # Collaboration, review & research issue template
```

## License & Citation

This specification and documentation set is licensed under the **[Apache License, Version 2.0](LICENSE)**. When referencing or adapting this architecture, please preserve attribution per [`NOTICE`](NOTICE) or use GitHub's **"Cite this repository"** button powered by [`CITATION.cff`](CITATION.cff).
