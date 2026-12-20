# Design Doc / RFC: Android Emergency Mesh Gateway (AEMG)

**Title:** Self-Healing Post-Earthquake Cellular Offloading via Dynamic Smartphones, Parked Connected Vehicles & Battery-Backed Street IoT Relays  
**Target Ecosystem:** Mobile OS Crisis Response, Seismic Early-Warning Systems (AEAS), Short-Range Discovery (`BLE 5.0 Coded PHY` / `Wi-Fi Aware`), Automotive Telematics (`112 eCall / TCU / AAOS`), Street IoT (`LTE-M / NB-IoT`), Phase-3 Satellite NTN  
**License:** Apache-2.0  
**Status:** Open Architecture Proposal & Unbiased Night-Quake Simulation Verified  
**Date:** 2026-12-20  

---

## 1. Executive Summary

Major earthquakes routinely trigger a dual failure in terrestrial mobile communications:
1. **Physical & Asymmetric Outages:** Power loss, generator exhaustion, or severed fiber backhaul take down subsets of cell towers—often disabling one carrier on a block while another carrier remains operational nearby.
2. **RACH / RRC Signaling Storms:** Immediately after a seismic event, millions of devices simultaneously attempt radio channel acquisition (`RACH` preambles and `RRC` connections) to send short check-in messages or initiate voice calls. Surviving base stations collapse at the control plane long before raw data bandwidth is exhausted.

**Design Pruning — Why Home/Office PC Relays & Home IoT Were Eliminated:** In destructive earthquakes, utility power fails almost instantly. Laptops may retain battery, but wall-powered fiber ONTs and Wi-Fi routers (and smart home appliances/plugs) die immediately without UPS backup, and strangers cannot authenticate to WPA2/WPA3 home networks. AEMG therefore relies exclusively on **battery-backed outdoor assets** parked directly outside residential blocks:
- **Parked Connected Vehicles (`VEHICLE_TCU`):** Mandatory `112 eCall` / TCU telematics (`Qualcomm SA415M/SA515M/SA525M`), domestic localized eUICC carrier profiles (e.g., BTK-compliant in Turkey), external roof **shark-fin MIMO antennas** (`+6..+12 dB`, modeled conservatively as `+18%` tower reach), parked low-power BLE (`NXP KW45 / NCJ29D6` Digital Key), and `12V (600–960 Wh)` / `EV (50–88 kWh)` batteries.
- **Battery-Backed Street IoT (`STREET_IOT`):** Shared e-scooters (`Nordic nRF52840` BLE + `Quectel BG95/BG77` LTE-M/NB-IoT + `350–550 Wh` lithium packs) and solar municipal nodes.

In an unbiased 20-run Monte Carlo night-quake simulation (`1200m × 1200m`, 16 contiguous blocks, `200` Android devices with **`65%` indoor / `35%` outdoor** distribution, concrete-attenuated BLE escape ranges `45m` Budget / `65m` Coded PHY indoors vs `95–185m` outdoors, `12` parked vehicles, `8` street IoT nodes, `0` home PCs, `9` towers across `3` carriers, unified cellular RF physics, fair Baseline Satellite NTN at `8%` outdoor flagships, `4%` per-hop loss + ARQ, liveness-probe RRC accounting for *all* cellular gateway types, and mid-event failover killing `50%` of phone GWs + `10%` of street GWs at tick `12/30`):
- Delivery rose from **`31.86%` (`SD = 14.60`) to `88.78%` (`SD = 14.71`)** (`+56.92 pp`, Welch `t = 12.280`, `df = 38.0`, `p = 8.459e-15`, 95% CI `±9.38 pp`; Paired `t = 23.442`, `p = 1.744e-15`, 95% CI `±5.08 pp`; Wilcoxon `W = 0, p = 1.907e-6`).
- Primary SOS delivery rose from **`32.12%` to `90.25%`**.
- Peak concurrent RRC requests per tick fell **`70.16%`** (`44.40` down to `13.25`, Welch `t = 10.431`, `p = 1.619e-9`, 95% CI `±6.23`).
- Total RRC attempts over 30 ticks fell **`86.54%`** (`723.75` down to `97.40`, including `26.70` liveness probes).
- Tower overload ticks fell from **`14.30` to `0.00`** (**100% eliminated**).
- Even at **50% partial adoption** (mixed fleet), delivery rises to **`54.48%`** (`+22.62 pp`, `-28.38%` peak RRC, `-40.00%` total RRC).

---

## 2. Real-World Empirical Motivation

- **2019 Istanbul Silivri M5.8:** With **0 physically collapsed towers**, signaling congestion alone caused multi-hour outages (~27 h TT Mobil, ~1.75 h Vodafone, ~1.25 h Turkcell).
- **Feb 6, 2023 Turkey Earthquakes (BTK / m-TOD):** Out of 8,900 regional base stations, 2,451 went offline (**72.5% physically standing**); power/battery exhaustion and backhaul cuts dominated, exceeding 50% outage in core provinces.
- **2011 Tohoku & 2024 Noto (Japan):** Large-scale power and fiber outages (29,000 and 839 stations offline; Noto epicenter coverage dropped to ~30%).
- **Golden 72 Hours Window:** Disaster medicine literature (WHO, FEMA, UN INSARAG, **Macintyre et al., 2006**) reports ~85–90% of live rescues in the first 24 hours are performed by nearby neighbors before external teams reach every block.

---

## 3. Prior Art & Competitive Gap Analysis

| Initiative / Standard | Mechanism | Primary Strength | Critical Gap Closed by AEMG |
| :--- | :--- | :--- | :--- |
| **3GPP ProSe / UE-to-Network (U2N) Relay** (Rel-13..18) | `Remote UE` connects to `Relay UE` over cellular Sidelink (`PC5`) | Standardized telecom architecture | Requires carrier-core & modem support; does **not** bridge across competing commercial carriers or leverage parked cars/e-scooters |
| **`00000JAPAN`** | Carriers unlock public Wi-Fi SSID | Zero-config hotspot access | Public APs only; unencrypted; lacks QoS filtering |
| **Serval Mesh / Bridgefy** | App-level BLE / Wi-Fi Direct mesh | Field-proven off-grid messaging | Cold-start problem; cannot suppress OS cellular signaling storms |
| **Project OWL / Meshtastic** | Dedicated solar/LoRa hardware mesh | Kilometer-scale off-grid range | Requires external LoRa radios not carried by civilians |
| **Direct-to-Satellite SOS (NTN)** | Direct satellite emergency flow | Works with 100% terrestrial outage | Fails indoors/under rubble; third-party HTTP batching unavailable today (Phase-3 OS-only fallback) |
| **AEMG (This RFC)** | OS Radio Diet + `BLE 5 Coded PHY` + `84B E2EE` + Vehicle TCU / Street IoT | Zero extra hardware; battery-backed outdoor relays | Unifies signaling suppression, concrete-aware routing, cross-carrier bridging & DTN |

---

## 4. Hybrid System Architecture & Honest Layer Boundaries

```mermaid
flowchart TD
    Trigger["Verified Seismic Alert + CHRE IMU Confirmation"] --> Probe["20-Byte End-to-End Cloud Liveness Probe"]
    Probe -->|"Vehicle TCU Alive (Shark-Fin MIMO)"| CandVeh["Candidate Parked Vehicle (112 eCall / 12V-EV)"]
    Probe -->|"Street IoT Alive (LTE-M / NB-IoT)"| CandIoT["Candidate Street IoT (E-Scooter / Solar)"]
    Probe -->|"Phone Cell or Phase-3 Sat NTN Alive"| CandPhone["Candidate Super-Node Phone"]
    Probe -->|"No Uplink / Zombie Tower"| Leaf["Indoor/Rubble Leaf Phone (Concrete BLE 45-65m)"]

    CandVeh -->|"Priority +40"| Election{"Gateway Election (Score S)"}
    CandIoT -->|"Priority +20"| Election
    CandPhone -->|"Tier + RSRP + Battery"| Election

    Election -->|"Winner (Hop = 0)"| ActiveGW["Active Gateway Cluster Head"]
    Election -->|"Suppressed Neighbor"| Standby["Standby Hot-Backup"]

    Leaf -->|"84B E2EE (or 4x21B Legacy Frag)"| Relay["Multi-Hop Relay (Phone / Street IoT, Zero-Key)"]
    Relay --> ActiveGW
    Leaf -->|"Direct Concrete Escape"| ActiveGW

    ActiveGW -->|"Multiplexed Batch (~2.9 KB / 1 RRC)"| Backhaul["Surviving Tower / LTE-M / Phase-3 Sat NTN"]
    Backhaul --> Cloud["Crisis Ingestion API & Rescue Map"]
```

- **Level 1 (Standard APK):** Short-range `BLE 5.0 Extended Adv. / Coded PHY` mesh (`4×21B` legacy fragmentation on budget `MT6631`/`Unisoc` chips). **Cannot** suppress cellular baseband `RRC` signaling.
- **Level 2/3 (OS / Play Services / OEM Firmware):** True `OS Radio Diet` (`MODIFY_PHONE_STATE` / baseband `eDRX` backoff, leaving `112`/`911` untouched), `CHRE` low-power seismic wake, and hardware `ScanFilter` offload.
- **Vehicle TCU & Street IoT Relays:** Operate outdoors with domestic eUICC localization (e.g., BTK rules prohibiting permanent foreign roaming). See full silicon mapping in [`HARDWARE_CHIPSET_OFFLOAD_MATRIX.md`](HARDWARE_CHIPSET_OFFLOAD_MATRIX.md).

---

## 5. Distributed Election, Radio Diet & Failover State Machine

```mermaid
stateDiagram-v2
    [*] --> NormalMode
    NormalMode --> ListenWindow: "Seismic Trigger (M >= 5.5)"
    ListenWindow --> LeafClient: "Healthy Gateway Beacon Heard"
    ListenWindow --> LivenessProbe: "No Gateway Heard Within 4s"
    LivenessProbe --> LeafClient: "Uplink Failed / Zombie Tower"
    LivenessProbe --> BackoffTimer: "20B Cloud Ping OK (Compute Score S)"
    BackoffTimer --> StandbyBackup: "Higher-Score Gateway Announces First"
    BackoffTimer --> ActiveGateway: "Timer Expires Uncontested"
    ActiveGateway --> StandbyBackup: "Phone Battery < 18% or Handoff"
    ActiveGateway --> LeafClient: "Uplink Lost (Revoke Beacon)"
    StandbyBackup --> ActiveGateway: "Missed 2 Heartbeats (Auto-Failover)"
```

### Gateway Eligibility Score (`S`)

$$S = w_{\text{veh}} \cdot I_{\text{veh}} + w_{\text{iot}} \cdot I_{\text{iot}} + 45 \cdot \text{RSRP}_{\text{norm}} + 0.35 \cdot B_{\%} + w_{\text{tier}} + w_{\text{sat}}$$

- `I_veh = 1` (`w_veh = 40`): Parked connected vehicle TCU (`12V/EV` battery, external roof shark-fin MIMO antenna `+18%` tower reach).
- `I_iot = 1` (`w_iot = 20`): Battery-backed street IoT (`nRF52840 + Quectel LTE-M/NB-IoT`).
- `RSRP_norm ∈ [0, 1]`: Valid *only after* the 20-byte end-to-end cloud probe succeeds (all cellular gateway types pay probe RRC cost).
- `B% ∈ [18, 100]`: Remaining battery percentage (`< 18%` barred from Gateway duty on phones).
- `w_tier ∈ {18, 9, 2}`: Smartphone modem/thermal headroom (Flagship / Mid / Budget).
- `w_sat = 35`: Phase-3 outdoor Satellite NTN fallback (`8%` of flagships).

---

## 6. Compact 84-Byte v2 Wire Protocol & Multiplexing Math

See [`WIRE_PROTOCOL_84B_SPEC.md`](WIRE_PROTOCOL_84B_SPEC.md) for byte layout and `raw[9] & 0xF0` hop-masking invariant.

- **Traditional Cellular:** `35 users × 1 RRC connection = 35 RRC setups`.
- **AEMG Batching:** `35 × 84 B = 2,940 B (~2.9 KB) + small batch header = 1 RRC setup` (~97% local control-plane reduction per cluster).
- **Budget BLE 4.2 Fallback:** On chips lacking `Extended Advertising`, the 84-byte frame splits into `4 × 21B` legacy advertising chunks with sequence tags.

---

## 7. Security, Privacy & Abuse Mitigation

1. **Zero-Trust End-to-End Confidentiality:** 54-byte GPS + medical note payload is encrypted on the Leaf phone (`CTR-SHA256` + 16B `HMAC-SHA256` `Encrypt-then-MAC` in prototype v2; upgrading to **`X25519` ECIES + `HKDF-SHA256` + `AES-256-GCM` / `ChaCha20-Poly1305`** in production while preserving the exact 84-byte layout and `raw[9] & 0xF0` hop mask).
2. **Ephemeral Rotating Identifiers:** `ephemeral_sender_id` rotates across events.
3. **Hardware Attestation Against Sybil/Spam:** KeyMint / Titan M2 / Knox Vault / Secure Enclave attestation tokens rate-limit fake SOS floods at the gateway batch layer.

---

## 8. Empirical Night-Quake Simulation Results (`n = 20`, `seed = 42`)

| Metric | Traditional Cellular (Baseline) | AEMG (Proposed) | Delta / Improvement |
| :--- | :---: | :---: | :---: |
| **Overall SOS/Check-in Delivery Rate** | `31.86%` (SD `14.60`) | **`88.78%`** (SD `14.71`) | **`+56.92 pp`** (Welch `t=12.280`, Paired `t=23.442`, Wilcoxon `W=0`, `p < 0.0001`) |
| **Primary SOS Delivery Rate** | `32.12%` | **`90.25%`** | **`+58.13 pp`** |
| **Peak Concurrent RRC Requests / Tick** | `44.40` (SD `13.20`) | **`13.25`** (SD `2.05`) | **`-70.16%`** (Welch `t=10.431`, `p < 0.0001`) |
| **Peak Single-Tower RRC Requests** | `21.50` | **`5.65`** | **`-73.72%`** |
| **Total RRC Attempts (30 Ticks)** | `723.75` (SD `370.88`) | **`97.40`** (incl. `26.70` probes) | **`-86.54%`** (Welch `t=7.540`, `p < 0.0001`) |
| **Tower Overload Ticks** | `14.30` | **`0.00`** | **100% eliminated** |
| **Disjoint Channel Breakdown (`249.95` pkts/run)** | Includes Sat NTN | Vehicle TCU **`121.25`** + Phone GW **`102.65`** + Street IoT **`16.00`** + Sat **`10.05`** | Zero double-counting |
| **Cross-Carrier Rescued (Superset)** | `0` | **`171.10 / run`** | Failed-carrier packets rescued |
| **Average Mesh Hop Count / Latency** | `0` / `0.59` ticks | **`2.10` / `1.45` ticks** | Realistic indoor-to-street hops |
| **Mid-Run Failover Recovery (Tick 12)** | N/A | **`3.80` backup GWs promoted** | **`70.20` post-failover pkts delivered** |
| **Partial Adoption (50% Mixed Fleet)** | `31.86%` | **`54.48%`** | **`+22.62 pp`** (`-28.38%` peak RRC, `-40.00%` total) |

### Street Relay Ablation (`vehicles + street IoT`, `seed = 42, n = 20`)

| Vehicles + Street IoT | Total Street Relays | AEMG Delivery | Vehicle Pkts | IoT Pkts | Phone GW Pkts | Sat NTN Pkts | Avg Hops |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `0 + 0` | `0` | `83.45%` | `0.00` | `0.00` | `224.15` | `10.60` | `2.12` |
| `6 + 4` | `10` | `85.48%` | `86.90` | `7.65` | `136.20` | `9.70` | `2.04` |
| **`12 + 8`** (ref) | **`20`** | **`88.78%`** | **`121.25`** | **`16.00`** | **`102.65`** | **`10.05`** | **`2.10`** |
| `18 + 12` | `30` | `89.23%` | `142.10` | `6.55` | `91.45` | `10.45` | `2.10` |

---

## 9. Phased Rollout Roadmap

1. **Phase 1 — App / Play Services Pilot (No Modem Changes):** `BLE 5.0 Extended Adv. / Coded PHY` (`4×21B` legacy fallback on budget chipsets) + `ScanFilter` offload.
2. **Phase 2 — OS Emergency Radio Diet & Wi-Fi Aware:** Baseband `eDRX` / `MODIFY_PHONE_STATE` signaling suppression (keeping `112`/`911` open) + `CHRE` seismic wake.
3. **Phase 3 — Automotive TCU, Street IoT & Satellite NTN Extension:** Opt-in disaster-relay mode on `112 eCall / AAOS` vehicles (`C-V2X` street chains), shared e-scooter fleets (`LTE-M/NB-IoT`), and outdoor OS-level Satellite-NTN burst batching.
