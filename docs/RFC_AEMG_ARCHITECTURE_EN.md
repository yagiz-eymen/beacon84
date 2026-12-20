# Design Doc / RFC: Android Emergency Mesh Gateway (AEMG)

**Title:** Self-Healing Post-Earthquake Cellular Offloading via Dynamic Smartphone Super-Node Gateways & Fixed-Line PC Relays  
**Target Ecosystem:** Mobile OS Crisis Response, Seismic Early-Warning Systems (AEAS), Short-Range Discovery (`BLE` / `Wi-Fi Aware` / `Nearby Connections`), Satellite NTN Emergency SOS  
**License:** Apache-2.0  
**Status:** Open Architecture Proposal & Simulation Verified  
**Date:** 2026-12-20  

---

## 1. Executive Summary

Major earthquakes routinely trigger a dual failure in terrestrial mobile communications:
1. **Physical & Asymmetric Outages:** Power loss, generator exhaustion, or severed fiber backhaul take down subsets of cell towers—often disabling one carrier in a neighborhood while another carrier's tower 300 meters away remains operational.
2. **RACH / RRC Signaling Storms:** Immediately after a seismic event, millions of devices simultaneously attempt radio channel acquisition (`RACH` preambles and `RRC` connections) to send short check-in messages or initiate voice calls. Surviving base stations collapse at the control plane long before raw data bandwidth is exhausted.

**Android Emergency Mesh Gateway (AEMG)** proposes turning existing one-way seismic early-warning receivers into a **two-way post-quake survival network**:
- **Cellular Radio Diet (Signaling Suppression):** Following a verified high-magnitude seismic trigger (early-warning alert + local IMU verification), non-critical devices suppress redundant cellular reconnection storms (while leaving native `112`/`911` emergency voice untouched) and form a short-range local mesh (`BLE 5.0` + `Wi-Fi Aware / Wi-Fi Direct`).
- **Dynamic Super-Node Gateway Election:** Devices verify *actual end-to-end cloud reachability* (not merely RF signal bars, avoiding "zombie towers" with severed fiber). A distributed score-and-backoff election promotes the strongest local candidates (flagship smartphones with healthy battery/RSRP, Satellite-SOS-capable devices outdoors, and opt-in fixed-line PCs) as cluster **Gateways**.
- **Cross-Carrier & Satellite Bridging:** Disconnected users on a failed carrier automatically route compact `84-byte` SOS/Safe payloads over `1–4` mesh hops to a Gateway on *any* surviving carrier, a fixed-fiber PC emergency Wi-Fi relay, or an outdoor Satellite NTN flagship.
- **Single-Session Multiplexing:** Instead of 35 smartphones hammering a surviving tower with 35 separate RRC setups, the Gateway batches 35 encrypted `84-byte` payloads into a single `~2.9 KB` transmission over **one** RRC session.

In a 20-run unbiased Monte Carlo urban disaster simulation (`2000m × 2000m`, 200 Android devices, 8 active PCs with 20% power/UPS outage, 9 towers across 3 carriers with unified cellular RF physics, fair Baseline Satellite NTN, 4% per-hop urban loss, dynamic battery drain, liveness-probe RRC accounting, and mid-event 50% gateway kill), AEMG raised overall SOS/check-in delivery from **31.15% (`SD = 12.97`) to 97.56% (`SD = 1.43`)** (**+66.41 percentage points**, Welch `t = 22.763`, `df = 19.47`, `p = 1.71e-15`, 95% CI `±6.10 pp`; Paired `t = 23.032`; Wilcoxon `W = 0, p = 1.91e-6`), reduced peak concurrent tower RRC requests by **64.56%** (`38.80` down to `13.75` per tick, `p < 0.0001`), reduced total RRC attempts over 30 ticks by **85.43%** (`612.45` down to `89.25`, including `28.05` liveness probes), and completely eliminated tower overload ticks (`7.90` down to `0.00`). Even at **50% partial adoption** (mixed fleet), delivery rises to **56.30%** (`+25.15 pp`, `-24.61%` peak RRC, `-39.15%` total RRC).

---

## 2. Real-World Empirical Motivation

- **2019 Istanbul Silivri M5.8:** With **0 physically collapsed towers**, signaling congestion alone caused multi-hour outages (~27 h TT Mobil, ~1.75 h Vodafone, ~1.25 h Turkcell).
- **Feb 6, 2023 Turkey Earthquakes (BTK / m-TOD):** Out of 8,900 regional base stations, 2,451 went offline (**72.5% physically standing**); power/battery exhaustion and backhaul cuts dominated, exceeding 50% outage in core provinces.
- **2011 Tohoku & 2024 Noto (Japan):** Large-scale power and fiber outages (29,000 and 839 stations offline; Noto epicenter coverage dropped to ~30%).
- **Golden 72 Hours Window:** Disaster medicine literature (WHO, FEMA, UN INSARAG, **Macintyre et al., 2006**) reports ~85–90% of live rescues in the first 24 hours are performed by local neighbors before external teams reach every block—underscoring why immediate, low-power local SOS propagation matters.

---

## 3. Prior Art & Competitive Gap Analysis

| Initiative / Standard | Mechanism | Primary Strength | Critical Gap Closed by AEMG |
| :--- | :--- | :--- | :--- |
| **3GPP ProSe / UE-to-Network (U2N) Relay** (LTE Rel-13, 5G NR Rel-17/18) | `Remote UE` connects to `Relay UE` over cellular Sidelink (`PC5`) | Standardized telecom architecture for public safety | Requires carrier-core & modem support; does **not** bridge across competing commercial carriers or leverage home PCs |
| **`00000JAPAN`** (Japan Disaster Wi-Fi) | Carriers open public Wi-Fi APs under a unified unencrypted SSID | Instant zero-config access near public hotspots | Covers only carrier public APs; unencrypted; lacks QoS filtering so media traffic clogs backhaul |
| **Serval Mesh / Bridgefy** | App-level `BLE` / `Wi-Fi Direct` multi-hop messaging | Proven in field trials without cell towers | **Cold-start problem** (neighbors rarely pre-install the same app); cannot suppress OS cellular signaling storms |
| **Project OWL ("DuckLinks") / Meshtastic** | Dedicated solar/LoRa hardware mesh + Wi-Fi captive portal | Long-range (`km`-scale) off-grid links | Requires specialized external LoRa hardware not carried by ordinary civilians |
| **Direct-to-Satellite SOS** (NTN) | Direct satellite emergency flow in dead zones | Works with 100% terrestrial outage | Fails indoors, under rubble, and in deep urban canyons; limited to newer flagships |
| **Academic D2D / DTN Aggregation** | Cluster-head election + store-and-forward routing | Validates energy-aware multi-hop offloading | Lacks OS-level integration, seismic trigger, hardware attestation, and fixed-PC Wi-Fi bridging |

Modern mobile OS ecosystems already possess the three foundational primitives—global seismic detection, cross-device short-range discovery, and direct satellite SOS. AEMG unifies them with zero extra consumer hardware.

---

## 4. Hybrid System Architecture

```mermaid
flowchart TD
    Trigger["Verified Seismic Alert + Local IMU Confirmation"] --> Probe["End-to-End Liveness Probe (20B Heartbeat)"]
    Probe -->|"Cloud Reachable: Phone Cell / Sat NTN"| CandPhone["Candidate Super-Node Phone"]
    Probe -->|"Fixed Fiber/UPS Alive (PC)"| CandPC["Candidate Fixed PC Emergency Relay"]
    Probe -->|"No Uplink / Zombie Tower"| Leaf["Leaf Node (Cellular Radio Diet Active)"]

    CandPhone -->|"Distributed Score + Spatial Suppression"| Election{"Gateway Election"}
    CandPC -->|"Highest Priority Score (AC + Fiber)"| Election

    ElectPlaceholder[" "]
    Election -->|"Winner (Hop = 0)"| ActiveGW["Active Gateway Cluster Head"]
    Election -->|"Suppressed Neighbor"| Standby["Standby Hot-Backup (Monitors Heartbeat)"]

    Leaf -->|"84B E2EE Payload (BLE / Wi-Fi Aware)"| Relay["Multi-Hop Relay Phone (1-4 Hops)"]
    Relay --> ActiveGW
    Leaf -->|"Direct 1-Hop"| ActiveGW

    ActiveGW -->|"Multiplexed Batch (~2.9 KB / 1 RRC Session)"| Backhaul["Surviving Tower / Fixed Fiber / Satellite NTN"]
    Backhaul --> Cloud["Crisis Ingestion API + Family Check-in & Rescue Map"]
    style ElectPlaceholder display:none
```

### Architectural Roles
- **Leaf Node:** Suppresses high-frequency cellular retries, encrypts an `84-byte` SOS/Safe envelope, and forwards it over `BLE` Extended Advertising / `Wi-Fi Aware` / `Wi-Fi Direct` toward the lowest-hop Gateway.
- **Multi-Hop Relay (`1..4` hops):** Forwards neighbor packets without decrypting them (with bounded `Store-and-Forward` DTN caching if no live gateway is in range).
- **Dynamic Phone Gateway:** Holds verified end-to-end connectivity via *any* surviving carrier or outdoor Satellite NTN; batches up to 35 nearby devices into one RRC session.
- **Fixed PC Emergency Relay (Opt-In):** Desktops/laptops with surviving broadband (`FTTH/DSL` + laptop battery or UPS) spin up a strictly firewalled emergency Wi-Fi hotspot forwarding **only** authenticated crisis API traffic (`score = 160`).
- **Standby Hot-Backup:** Suppresses redundant broadcasts while a healthy Gateway covers the cluster, promoting within seconds if the active Gateway drops battery, loses backhaul, or goes offline.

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
    ActiveGateway --> StandbyBackup: "Battery < 18% or Graceful Handoff"
    ActiveGateway --> LeafClient: "Uplink Lost (Revoke Beacon)"
    StandbyBackup --> ActiveGateway: "Missed 2 Heartbeats (Auto-Failover)"
    LeafClient --> RelayNode: "Downstream Peer Requests Hop"
    RelayNode --> LeafClient: "Cluster Re-converged"
```

### Gateway Eligibility Score (`S`)

$$S = w_{\text{pc}} \cdot I_{\text{pc}} + 45 \cdot \text{RSRP}_{\text{norm}} + 0.35 \cdot B_{\%} + w_{\text{tier}} + w_{\text{sat}}$$

- `I_pc = 1` for UPS/battery-backed fixed-fiber PCs (`w_pc = 160`).
- `RSRP_norm ∈ [0, 1]` measures cellular link margin *only after* the 20-byte end-to-end cloud probe succeeds.
- `B% ∈ [18, 100]` is remaining battery percentage (`< 18%` barred from Gateway duty).
- `w_tier ∈ {18, 9, 2}` reflects modem/thermal headroom (Flagship / Mid / Budget).
- `w_sat = 35` applies when terrestrial towers fail and outdoor Satellite NTN is reachable.

---

## 6. Compact 84-Byte v2 Wire Protocol & Multiplexing Math

See the standalone specification in [`WIRE_PROTOCOL_84B_SPEC.md`](WIRE_PROTOCOL_84B_SPEC.md).

- **Traditional Cellular:** `35 users × 1 RRC connection = 35 RRC setups`.
- **AEMG Batching:** `35 × 84 B = 2,940 B (~2.9 KB) + small batch header = 1 RRC setup` (~97% local control-plane reduction per cluster).

---

## 7. Security, Privacy & Abuse Mitigation

1. **Zero-Trust End-to-End Confidentiality:** The 54-byte GPS + medical note payload is encrypted before leaving the Leaf phone (`CTR-SHA256` + 16-byte truncated `HMAC-SHA256` `Encrypt-then-MAC` in prototype v2; upgrading seamlessly to **`X25519` ECIES + `HKDF-SHA256` + `AES-256-GCM` / `ChaCha20-Poly1305`** in production while preserving the exact 84-byte wire framing and `raw[9] & 0xF0` hop-masking invariant).
2. **Ephemeral Rotating Identifiers:** `ephemeral_sender_id` rotates across events to prevent persistent third-party tracking.
3. **Sybil & Spam Mitigation:** Hardware-backed attestation tokens (`Play Integrity` / KeyMint) and rate limiting apply at the gateway batch layer.
4. **Strict Firewall Allowlist on PC Relays:** Opt-in PC relays block all general internet traffic at the emergency virtual interface, forwarding only crisis-ingestion endpoints.

---

## 8. Empirical Simulation Results (`n = 20`, `seed = 42`)

| Metric | Traditional Cellular (Baseline) | AEMG (Proposed) | Delta / Improvement |
| :--- | :---: | :---: | :---: |
| **Overall SOS/Check-in Delivery Rate** | `31.15%` (SD `12.97`) | **`97.56%`** (SD `1.43`) | **`+66.41 pp`** (Welch `t=22.763`, `p < 0.0001`) |
| **Primary SOS Delivery Rate** | `31.15%` | **`98.45%`** | **`+67.30 pp`** |
| **Peak Concurrent RRC Requests / Tick** | `38.80` (SD `12.21`) | **`13.75`** (SD `3.64`) | **`-64.56%`** (Welch `t=8.792`, `p < 0.0001`) |
| **Peak Single-Tower RRC Requests** | `17.20` | **`5.15`** | **`-70.06%`** |
| **Total RRC Attempts (30 Ticks)** | `612.45` (SD `303.67`) | **`89.25`** (incl. `28.05` probes) | **`-85.43%`** (Welch `t=7.666`, `p < 0.0001`) |
| **Tower Overload Ticks** | `7.90` | **`0.00`** | **100% eliminated** |
| **Disjoint Channel Delivery (`274.35` pkts/run)** | Sat NTN: `5.30` | PhoneGW **`150.20`** + PC **`95.60`** + Sat **`28.55`** | Zero double-counting |
| **Cross-Carrier Rescued (Superset)** | `0` | **`219.30 / run`** | Failed-carrier packets rescued |
| **Average Mesh Hop Count / Latency** | `0` / `0.62` ticks | **`1.68` / `1.20` ticks** | `+0.58` ticks |
| **Mid-Run Failover Recovery (Tick 12)** | N/A | **`7.85` backup GWs promoted** | **`77.45` post-failover pkts delivered** |
| **Partial Adoption (50% Mixed Fleet)** | `31.15%` | **`56.30%`** | **`+25.15 pp`** (`-24.61%` peak RRC, `-39.15%` total) |

---

## 9. Phased Rollout Roadmap for Mobile OS Platforms

1. **Phase 1 — Play Services Opt-In Pilot (Zero OS/Modem Changes):** Ship the `84-byte` mesh exchange via cross-device short-range APIs (`Nearby Connections` + `BLE 5.0`), triggered alongside high-severity seismic alerts.
2. **Phase 2 — OS-Level Emergency Radio Diet & Wi-Fi Aware:** Introduce adaptive cellular backoff (`Radio Diet`) when a verified Gateway covers the device, cutting total RRC attempts by >85% (simulated: `-85.43%` total, `-64.56%` peak) while keeping `112`/`911` emergency voice paths intact.
3. **Phase 3 — Desktop Emergency Relay & Satellite NTN Mesh Extension:** Enable opt-in emergency relay mode on Windows/ChromeOS/Linux broadband hosts and allow outdoor Satellite-SOS devices to batch compact `84-byte` neighbor distress bursts from inside damaged buildings.
