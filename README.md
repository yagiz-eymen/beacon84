# Android Emergency Mesh Gateway (AEMG)

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](LICENSE)
[![Type: Open Architecture & RFC](https://img.shields.io/badge/Type-Open%20Architecture%20%26%20RFC-0e7490.svg)](docs/RFC_AEMG_ARCHITECTURE_EN.md)
[![Protocol: 84--Byte Zero--Trust E2EE](https://img.shields.io/badge/Wire%20Protocol-84--Byte%20v2%20E2EE-15803d.svg)](docs/WIRE_PROTOCOL_84B_SPEC.md)
[![Contributions: Welcome](https://img.shields.io/badge/Contributions-Welcome-7e22ce.svg)](CONTRIBUTING.md)

> **An open, hardware-free architecture proposal & engineering RFC** for turning everyday smartphones and fixed-line home/office PCs into a self-healing, zero-trust emergency mesh network during post-earthquake cellular collapse.
>
> **Scope notice:** This repository intentionally publishes **only the open concept, architecture RFC, wire-protocol specification, and collaboration notes** under **Apache-2.0**—without a website or binary bundle—so engineers, disaster-response teams, researchers, and OS platform developers can review, critique, cite, and build upon the idea freely.

**Quick Navigation:** [English Overview](#1-why-networks-collapse-in-the-golden-72-hours) · [Architecture RFC (EN)](docs/RFC_AEMG_ARCHITECTURE_EN.md) · [84-Byte Wire Spec](docs/WIRE_PROTOCOL_84B_SPEC.md) · [Türkçe Özet](#6-turkce-proje-fikri-mimari-ozet-ve-acik-cagri) · [Türkçe Detaylı Rehber](docs/CONCEPT_AND_ARCHITECTURE_TR.md) · [Contribute](CONTRIBUTING.md)

---

## 1. Why Networks Collapse in the Golden 72 Hours

After major earthquakes, mobile networks rarely fail solely because cell towers fall to the ground. Real-world post-disaster telemetry shows three overlapping failure modes:

1. **Control-Plane Signaling Storms (RACH / RRC Collapse):** Surviving towers exhaust their random-access (`RACH`) and radio-resource-control (`RRC`) signaling slots when millions of phones retry voice calls and check-ins simultaneously—even though each person's urgent payload ("I am trapped / GPS / status") is under 100 bytes.
   - **2019 Istanbul Silivri M5.8:** **0 collapsed towers**, yet pure signaling congestion caused outages of ~27 h (TT Mobil), ~1.75 h (Vodafone), and ~1.25 h (Turkcell).
   - **Feb 6, 2023 Turkey Earthquakes:** Out of 8,900 regional base stations reported by BTK/m-TOD, 2,451 went offline (**72.5% physically standing**); power/generator exhaustion and backhaul cuts drove most outages (exceeding 50% in core provinces such as Hatay and Kahramanmaraş).
   - **2011 Tohoku & 2024 Noto (Japan):** Severe power and backhaul losses (29,000 and 839 stations respectively; Noto epicenter coverage fell to ~30%).
2. **"Zombie Towers" (RF Up, Backhaul Dead):** Battery-backed towers with severed fiber still broadcast strong RF bars. Phones keep camping on and retrying unreachable sites instead of seeking alternate exits.
3. **Asymmetric Carrier Survival:** Competing carriers use independent fiber rings and backup power. One operator can be dark on a street while another operator works 300 meters away.

Medical disaster literature (WHO, FEMA, UN INSARAG, **Macintyre et al., 2006**) underscores why the **first 24–72 hours** matter most: ~85–90% of live rescues during the initial window are carried out by nearby neighbors before external teams arrive.

---

## 2. The Core Idea: AEMG in Six Pillars

**Android Emergency Mesh Gateway (AEMG)** proposes turning existing OS early-warning primitives (such as seismic alerts + local short-range radios) into a **two-way, zero-hardware survival bridge**:

1. **OS Cellular Radio Diet (Signaling Suppression):** After a verified high-magnitude seismic trigger, leaf devices throttle redundant cellular reconnection storms (while leaving native `112`/`911` emergency voice untouched) and shift check-in traffic onto short-range `BLE 5.0` / `Wi-Fi Aware`.
2. **20-Byte End-to-End Liveness Probe:** Candidate gateways test *true cloud reachability*, not just RF signal bars, eliminating fiber-cut "zombie towers".
3. **Score-Based Super-Node Election & Spatial Suppression:** One optimal node per local cluster becomes the active **Gateway** (`score S`), while strong neighbors remain silent `Standby` hot-backups to prevent channel saturation.
4. **Cross-Carrier, Home-PC Fiber & Outdoor Satellite Multiplexing:** Disconnected phones on a failed carrier route compact `84-byte` frames over `1–4` mesh hops to *any* surviving carrier, an opt-in fixed-fiber PC emergency Wi-Fi relay (firewalled strictly to crisis API endpoints), or an outdoor Satellite-NTN device. Instead of **35 separate RRC setups**, the gateway sends `35 × 84 B ≈ 2.9 KB` over **1 RRC session**.
5. **Zero-Trust 84-Byte v2 Encrypt-then-MAC Envelope:** Coordinates and medical notes are encrypted *before* leaving the sender's phone. Intermediate neighbor relays see no plaintext yet can safely increment the unauthenticated `hop_count` nibble (`raw[9] & 0x0F`). Full layout: [`docs/WIRE_PROTOCOL_84B_SPEC.md`](docs/WIRE_PROTOCOL_84B_SPEC.md).
6. **Sub-Second Auto-Failover & DTN Rescue Islands:** If a gateway drops below `18%` battery or goes offline, a nearby `Standby` node promotes automatically. Completely isolated clusters cache encrypted envelopes (`Store-and-Forward DTN`) until a passing rescuer, vehicle, or drone sweeps them into a live mesh.

```mermaid
flowchart TD
    Trigger["Verified Seismic Trigger (AEAS / CellBroadcast + Local IMU)"] --> Probe["20-Byte End-to-End Cloud Liveness Probe"]
    Probe -->|"Cell or Satellite NTN Alive"| CandPhone["Candidate Super-Node Phone"]
    Probe -->|"Fixed Fiber/UPS Alive (Opt-In PC)"| CandPC["Candidate Fixed PC Emergency Relay"]
    Probe -->|"No Uplink / Zombie Tower"| Leaf["Leaf Node (Radio Diet Active)"]

    CandPhone -->|"Score S + Spatial Suppression"| Elect{"Gateway Election"}
    CandPC -->|"Highest Priority (AC + Fiber)"| Elect

    Elect -->|"Winner (Hop = 0)"| GW["Active Gateway Cluster Head"]
    Elect -->|"Suppressed Neighbor"| SB["Standby Hot-Backup"]

    Leaf -->|"84B E2EE Frame (BLE / Wi-Fi Aware)"| Relay["Multi-Hop Relay (1-4 Hops, Zero-Key)"]
    Relay --> GW
    Leaf -->|"Direct 1-Hop"| GW

    GW -->|"Multiplexed Batch (~2.9 KB / 1 RRC)"| Backhaul["Surviving Carrier / Fixed Fiber / Satellite NTN"]
    Backhaul --> Cloud["Crisis Ingestion API & Rescue Dispatch Map"]
```

```mermaid
stateDiagram-v2
    [*] --> NormalMode
    NormalMode --> ListenWindow: "Seismic Alert (M >= 5.5)"
    ListenWindow --> LeafClient: "Healthy Gateway Beacon Heard"
    ListenWindow --> LivenessProbe: "No Beacon Within 4s"
    LivenessProbe --> LeafClient: "Backhaul Dead / Zombie Tower"
    LivenessProbe --> BackoffTimer: "20B Cloud Probe OK (Compute S)"
    BackoffTimer --> StandbyBackup: "Higher-Score Gateway Elected First"
    BackoffTimer --> ActiveGateway: "Timer Expires Uncontested"
    ActiveGateway --> StandbyBackup: "Battery < 18% or Handoff"
    ActiveGateway --> LeafClient: "Uplink Lost"
    StandbyBackup --> ActiveGateway: "Missed 2 Heartbeats (Failover)"
```

**Gateway Eligibility Score:**

$$S = w_{\text{pc}} \cdot I_{\text{pc}} + 45 \cdot \text{RSRP}_{\text{norm}} + 0.35 \cdot B_{\%} + w_{\text{tier}} + w_{\text{sat}}$$

Where `w_pc = 160` prioritizes UPS/battery-backed fiber PCs, `RSRP_norm` applies *only after* the 20-byte cloud probe succeeds, `B% >= 18` preserves personal SOS battery life, `w_tier ∈ {18, 9, 2}` reflects modem/thermal headroom, and `w_sat = 35` enables outdoor Satellite-NTN relaying when terrestrial towers fail.

---

## 3. Prior Art & Competitive Gap Matrix

| System / Standard | Mechanism | Primary Strength | Gap Closed by AEMG |
| :--- | :--- | :--- | :--- |
| **3GPP ProSe / U2N Relay** (Rel-13..18) | `PC5` sidelink relay UE | Standardized public-safety telecom spec | Requires carrier-core & modem support; no cross-carrier bridging or home-PC relays |
| **`00000JAPAN`** | Carriers unlock public Wi-Fi SSID | Zero-config hotspot access | Street APs only; no phone/PC relays; unencrypted; lacks QoS filtering |
| **Serval Mesh / Bridgefy** | App-level BLE / Wi-Fi Direct mesh | Field-proven off-grid messaging | Cold-start problem (must pre-install same app); cannot suppress OS RRC storms |
| **Project OWL / Meshtastic** | Dedicated solar LoRa hardware mesh | Kilometer-scale off-grid range | Requires external LoRa radios not carried by everyday civilians |
| **Android Satellite SOS** | Direct-to-satellite emergency flow | Works with 100% terrestrial outage | Fails indoors, under rubble, and in urban canyons; does not stop RRC storms |
| **AEMG (This RFC)** | OS Radio Diet + Election + 84B E2EE + PC/Sat | Zero extra hardware; unifies existing OS primitives | Combines signaling suppression, cross-carrier bridging, PC fiber & DTN in one spec |

---

## 4. Monte Carlo Validation Summary (`n = 20`, `seed = 42`)

Evaluated over a `2000m × 2000m` urban zone (`200` Android phones, `8` active fixed PCs with `20%` outage, `9` towers across `3` carriers, equal RF physics & fair Satellite NTN baseline, `4%` per-hop loss + ARQ, dynamic battery drain, liveness-probe RRC accounting, and an abrupt `50%` active gateway kill at tick `12/30`):

| Metric | Traditional Cellular (Baseline) | AEMG (Proposed) | Improvement |
| :--- | :---: | :---: | :---: |
| **Overall SOS / Check-in Delivery** | `31.15%` (SD `12.97`) | **`97.56%`** (SD `1.43`) | **`+66.41 pp`** (Welch `t=22.763`, `p < 0.0001`) |
| **Primary SOS Delivery** | `31.15%` | **`98.45%`** | **`+67.30 pp`** |
| **Peak Concurrent RRC / Tick** | `38.80` (SD `12.21`) | **`13.75`** (SD `3.64`) | **`-64.56%`** (`t=8.792`, `p < 0.0001`) |
| **Total RRC Attempts (30 Ticks)** | `612.45` (SD `303.67`) | **`89.25`** (incl. `28.05` probes) | **`-85.43%`** (`t=7.666`, `p < 0.0001`) |
| **Tower Overload Ticks** | `7.90` | **`0.00`** | **100% eliminated** |
| **Disjoint Channel Breakdown** | Sat NTN: `5.30` | PhoneGW `150.20` + PC Fiber `95.60` + Sat `28.55` | Total `274.35` pkts/run (no double count) |
| **Cross-Carrier Rescued (Superset)** | `0` | **`219.30` / run** | Rescued via any alternate exit |
| **Partial Adoption (50% Mixed Fleet)** | `31.15%` | **`56.30%`** | **`+25.15 pp`** (`-24.61%` peak RRC) |

Full engineering details: [`docs/RFC_AEMG_ARCHITECTURE_EN.md`](docs/RFC_AEMG_ARCHITECTURE_EN.md).

---

## 5. Where Others Can Reuse This Idea & Help Wanted

This RFC is published under **Apache-2.0** so anyone can implement, benchmark, fork, or standardize pieces of it—even inside commercial or public-safety platforms:

- **Android / AOSP & Short-Range Radio Engineers:** Measure real-world `BLE 5.0 Extended Advertising` vs. `Wi-Fi Aware` discovery latency, duty-cycle battery cost, and indoor attenuation across mixed chipsets.
- **Cryptography & Anti-Abuse Reviewers:** Audit the `84-byte` v2 `Encrypt-then-MAC` hop-masking invariant and refine the production `X25519 + HKDF-SHA256 + AES-256-GCM` + `Play Integrity` attestation profile.
- **Telecom & Disaster Researchers:** Model 3GPP `ACB` / adaptive RRC backoff interactions with cellular carriers and compare against `ProSe U2N` coexistence.
- **Search-and-Rescue / Civic Tool Builders:** Adapt the compact `84-byte` zero-trust frame for LoRa gateways, drone/vehicle DTN couriers, municipal Wi-Fi portals, or campus emergency relays.

Open an issue using our [Open Collaboration template](.github/ISSUE_TEMPLATE/open_collaboration.md) or read [`CONTRIBUTING.md`](CONTRIBUTING.md).

---

## 6. Türkçe Proje Fikri, Mimari Özet ve Açık Çağrı

Bu depo **bilinçli olarak yalnızca proje fikrini, açık mimari RFC dokümanlarını ve 84-byte paket standardını** **Apache-2.0** lisansı altında paylaşır (web arayüzü veya derlenmiş ikili dosyalar eklenmemiştir). Amaç; afet iletişimi, mobil ağlar, gömülü sistemler, kriptografi veya arama-kurtarma üzerine çalışan herkesin fikri inceleyebilmesi, geliştirebilmesi ve kendi araçlarında güvenle kullanabilmesidir.

### Problem Nedir?
Büyük depremlerden sonra şebekelerin kilitlenmesinin tek sebebi yıkılan kuleler değildir:
- **Sinyal Fırtınası (RACH/RRC Tıkanması):** Herkes aynı anda arama veya konum paylaşmaya çalıştığında, ayakta duran baz istasyonları veri kapasitesinden önce *bağlantı kabul kapısında* kilitlenir. Örneğin 2019 Silivri M5.8 depreminde fiziksel kule yıkımı olmadığı hâlde operatörlerde 27 saate varan kesintiler yaşandı; 6 Şubat 2023 verilerinde ise bölgedeki kulelerin `%72.5`'i fiziksel olarak ayaktaydı.
- **Zombi Baz İstasyonları:** Fiber arka hattı kopmuş ama aküsü süren kuleler telefonda "çekiyor" görünmeye devam eder; telefonlar boşuna oraya yüklenir.
- **Operatörler Arası Yalıtım:** Aynı sokakta A operatörü tamamen susarken 300 metre ötede C operatörü veya fiber internetli bir bilgisayar çalışıyor olabilir.

### AEMG Fikri Nasıl Çalışır? (3 Basit Benzetme)
1. **Otobüs Etkisi (Tek Hattan Çıkış):** Dar bir köprüden 35 kişinin ayrı ayrı 35 arabayla geçmeye çalışması trafiği kilitler. AEMG'de her mahallede gerçek bulut çıkışı doğrulanan en güçlü telefon (veya fiber internetli ev/ofis bilgisayarı) **Gateway (Ağ Geçidi)** seçilir ve 35 kişinin minik `84-byte` mesajını tek bir pakette (`~2.9 KB`) **tek bağlantıyla** iletir.
2. **Mühürlü Zarf (Sıfır Güvenli Şifreleme):** Konum ve acil not daha telefondan çıkmadan şifrelenir. Ara röle görevi yapan komşu telefonlar zarfın içini asla göremez; yalnızca anahtar gerektirmeyen sıçrama sayacını (`hop_count`) `1` artırıp bir sonraki komşuya aktarır.
3. **Bayrak Yarışı (Otomatik Yedekleme & DTN):** Öncü telefonun pili `%18`'in altına düşerse veya kapanırsa yanında sessizce bekleyen yedek telefon (`Standby`) görevi otomatik devralır. Bölge tamamen kopuksa paketler şifreli olarak komşular arasında bekletilir (`DTN`) ve geçen ilk kurtarma ekibi veya İHA tarafından canlı ağa taşınır.

### Bu Fikir Başka Nerelerde İşe Yarar?
- Arama-kurtarma dronları / araçları için `84-byte` şifreli DTN veri toplama formatı
- Belediye, okul, yurt veya ofis Wi-Fi ağlarında acil durum röle protokolü
- Tünel, maden ve kırsal afet alanlarında LoRa/BLE köprü mimarisi
- Android, Linux ve açık kaynak kriz haritalama projelerinde hafif veri taşıma katmanı

Ayrıntılı Türkçe teknik anlatım: [`docs/CONCEPT_AND_ARCHITECTURE_TR.md`](docs/CONCEPT_AND_ARCHITECTURE_TR.md).

---

## Repository Structure

```text
├── LICENSE                                # Apache License 2.0
├── NOTICE                                 # Attribution notice (Apache-2.0 §4(d))
├── CITATION.cff                           # Native GitHub citation metadata
├── CONTRIBUTING.md                        # How to propose improvements or collaborate
├── README.md                              # Bilingual (EN/TR) open concept hub
├── docs/
│   ├── RFC_AEMG_ARCHITECTURE_EN.md        # Full English Engineering Design Doc / RFC
│   ├── CONCEPT_AND_ARCHITECTURE_TR.md     # Full Turkish Concept & Architecture Guide
│   └── WIRE_PROTOCOL_84B_SPEC.md          # 84-byte v2 Encrypt-then-MAC Wire Spec
└── .github/ISSUE_TEMPLATE/
    └── open_collaboration.md              # Collaboration, review & research issue template
```

## License & Citation

This specification and documentation set is licensed under the **[Apache License, Version 2.0](LICENSE)**. When referencing or adapting this architecture, please preserve attribution per [`NOTICE`](NOTICE) or use GitHub's **"Cite this repository"** button powered by [`CITATION.cff`](CITATION.cff).
