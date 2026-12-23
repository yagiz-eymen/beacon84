<p align="center">
  <img src="assets/imdat84-logo.svg" alt="İmdat84 — Uçtan Uca Şifreli 84-Bayt Acil Durum Mesh Protokolü" width="540" />
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/Lisans-Apache--2.0-blue.svg" alt="Lisans: Apache-2.0" /></a>
  <a href="docs/CONCEPT_AND_ARCHITECTURE_TR.md"><img src="https://img.shields.io/badge/Tür-Açık%20Mimari%20%26%20RFC-0e7490.svg" alt="Tür: Açık Mimari & RFC" /></a>
  <a href="docs/WIRE_PROTOCOL_84B_SPEC.md"><img src="https://img.shields.io/badge/Protokol-84--Bayt%20v2%20E2EE-15803d.svg" alt="Protokol: 84-Bayt v2 E2EE" /></a>
  <a href="docs/HARDWARE_CHIPSET_OFFLOAD_MATRIX.md"><img src="https://img.shields.io/badge/Donanım-Çip%20Uyum%20Matrisi-b45309.svg" alt="Donanım Matrisi: Telefon, Araç & IoT" /></a>
  <a href="CONTRIBUTING.md"><img src="https://img.shields.io/badge/Katkıya-Açık-7e22ce.svg" alt="Katkıya Açık" /></a>
</p>

> **Sıfır ek donanım maliyetli, açık kaynaklı afet mesh protokolü:** Büyük depremler sonrasında çöken hücresel haberleşmede sıradan akıllı telefonları, **park halindeki bağlı araçları (`112 eCall / TCU`)** ve **bataryalı sokak IoT düğümlerini (paylaşımlı e-scooter ve güneş panelli belediye direkleri)** kendi kendini onaran, uçtan uca şifreli bir acil durum kurtarma ağına dönüştürür.

**Hızlı Erişim:** [Neden Çöker?](#1-altın-72-saatte-şebekeler-neden-çöker) · [İmdat84'ün 6 İlkesi](#2-temel-fikir-altı-maddede-i̇mdat84) · [84-Bayt Protokol Şartnamesi](docs/WIRE_PROTOCOL_84B_SPEC.md) · [Referans Test Vektörleri](test-vectors/imdat84_v2_vectors.json) · [Donanım Çip Matrisi](docs/HARDWARE_CHIPSET_OFFLOAD_MATRIX.md) · [Türkçe Detaylı Rehber](docs/CONCEPT_AND_ARCHITECTURE_TR.md) · [English RFC](docs/RFC_IMDAT84_ARCHITECTURE_EN.md) · [English Summary](#7-english-summary)

---

## 1. Altın 72 Saatte Şebekeler Neden Çöker?

Büyük depremlerden sonra mobil iletişim nadiren yalnızca baz istasyonlarının fiziksel olarak yıkılması yüzünden kesilir:

1. **Kontrol Düzlemi Sinyalizasyon Fırtınası (`RACH / RRC` Çöküşü):** Milyonlarca cihaz aynı anda sesli arama ve durum bildirimi başlatmaya çalıştığında, ayakta kalan kuleler veri bant genişliğinden önce rastgele erişim (`RACH`) ve radyo kaynak kontrol (`RRC`) kanallarında kilitlenir — üstelik her acil konum/not paketi 100 baytın altındadır.
   - **2019 İstanbul Silivri M5.8:** **0 yıkılan baz istasyonu** olmasına rağmen salt sinyalizasyon tıkanıklığı yüzünden TT Mobil'de ~27 saat, Vodafone'da ~1,75 saat ve Turkcell'de ~1,25 saat kesinti yaşandı.
   - **6 Şubat 2023 Kahramanmaraş Depremleri (BTK / m-TOD):** Bölgedeki 8.900 baz istasyonunun 2.451'i devre dışı kaldı (**%72,5'i fiziksel olarak ayaktaydı**); kesintilerin ana nedeni enerji/jeneratör tükenmesi ve fiber kopmalarıydı (Hatay ve Kahramanmaraş merkezlerinde >%50).
   - **2011 Tohoku ve 2024 Noto (Japonya):** Sırasıyla ~29.000 ve 839 istasyon enerji ve arka hat kesintisinden etkilendi; Noto merkezinde kapsama ~%30'a düştü.
2. **"Zombi Baz İstasyonları" (RF Açık, Arka Hat Kopuk):** Aküsü çalışan ama fiber bağlantısı kopmuş kuleler telefon ekranında tam sinyal çubuğu gösterir. Cihazlar başka çıkış aramak yerine erişilemeyen bu kulelere sürekli bağlanmayı dener.
3. **Asimetrik Operatör Sağkalımı:** Rakip operatörler bağımsız fiber halkaları ve jeneratör altyapıları kullanır. Aynı sokakta bir operatör tamamen kesikken başka bir operatörün istasyonu çalışıyor olabilir.

Afet tıbbı literatürü (WHO, FEMA, UN INSARAG, **Macintyre vd., 2006**) ilk **24–72 saatin** hayati önemini vurgular: ilk 24 saatteki canlı kurtarmaların yaklaşık **%85–90'ı** dış ekipler yetişmeden hemen yakındaki komşular tarafından gerçekleştirilir.

---

## 2. Temel Fikir: Altı Maddede İmdat84

1. **İşletim Sistemi Hücresel Radyo Diyeti (`OS Radio Diet` — Yalnızca Seviye 2/3):** Doğrulanmış büyük bir sarsıntı tetikleyicisinin ardından işletim sistemi / Play Services / OEM katmanı, yaprak cihazlardaki gereksiz hücresel yeniden bağlanma fırtınalarını kısar (`112`/`911` acil sesli aramaları kesinlikle açık kalır) ve durum bildirimlerini kısa menzilli `BLE 5.0 Coded PHY` / `Wi-Fi Aware` katmanına aktarır. *(Gerçekçi sınır: Standart bir Seviye 1 Play Store APK'sı baseband RRC fırtınasını susturamaz.)*
2. **20-Bayt Uçtan Uca Canlılık Yoklaması:** Aday ağ geçitleri (telefon, bağlı araç ve sokak IoT) yalnızca RF sinyal çubuğuna değil *gerçek bulut erişilebilirliğine* (`GET /health`) bakar; fiberi kopuk zombi kuleler elenir.
3. **Puan Tabanlı Süper-Düğüm Seçimi ve Sokak Önceliği:** Her yerel kümede en uygun tek düğüm aktif **Ağ Geçidi (`Skor S`)** olur. Sivil telefon pillerini korumak için dış mekanda bataryası güçlü **park halindeki bağlı araçlara (`VEHICLE_TCU`)** ve **paylaşımlı e-scooter / güneş panelli sokak IoT cihazlarına (`STREET_IOT`)** öncelik verilir; güçlü komşular sessiz `Standby` yedekte bekler.
4. **Çapraz Operatör, Betonarme Kaçışı ve Faz-3 Uydu NTN:** Bina içi ve enkaz altındaki telefonlar betonarmeden kısa çoklu sıçramalarla (`45–65 m` BLE kaçış yarıçapı) sokaktaki araçlara, IoT düğümlerine veya *çalışan herhangi bir operatördeki* (BTK uyumlu yerel eUICC) açık hava telefonlarına ulaşır. Geçit, **35 ayrı RRC bağlantısı** yerine `35 × 84 B ≈ 2,9 KB` veriyi **tek RRC oturumunda** yollar.
5. **Uçtan Uca Şifreli 84-Bayt v2 `Encrypt-then-MAC` Zarfı:** Koordinatlar ve tıbbi not gönderici telefondan çıkmadan şifrelenir. Ara röleler (telefon, araç veya e-scooter) düz metni göremez ama anahtar gerektirmeyen `hop_count` alanını (`raw[9] & 0x0F`) güvenle artırabilir. Tam şartname: [`docs/WIRE_PROTOCOL_84B_SPEC.md`](docs/WIRE_PROTOCOL_84B_SPEC.md). Bütçe BLE 4.2 çiplerinde (`MT6631`, `Unisoc`) çerçeve **`4 × 21 B` legacy parçalama** ile bölünür.
6. **Otomatik Devralma (`Failover`) ve DTN Kurtarma Adaları:** Telefon geçidi `%18` pilin altına düşer veya kapanırsa en güçlü `Standby` yedek otomatik devralır. Dış bağlantısı tamamen kopuk enkaz kümeleri şifreli zarfları (`Store-and-Forward DTN`) önbellekte tutar; geçen ilk kurtarma ekibi, araç veya İHA veriyi canlı ağa taşır.

```mermaid
flowchart TD
    Trigger["Doğrulanmış Sismik Tetikleyici (AEAS / CellBroadcast + CHRE IMU)"] --> Probe["20-Bayt Uçtan Uca Bulut Canlılık Yoklaması"]
    Probe -->|"Dış Mekan Araç TCU Canlı (Shark-Fin MIMO)"| CandVeh["Aday Bağlı Araç (112 eCall / 12V-EV)"]
    Probe -->|"Sokak IoT Canlı (LTE-M / NB-IoT)"| CandIoT["Aday Sokak IoT (E-Scooter / Güneş Panelli)"]
    Probe -->|"Telefon Hücresel veya Faz-3 Uydu NTN Canlı"| CandPhone["Aday Süper-Düğüm Telefon"]
    Probe -->|"Çıkış Yok / Zombi Kule"| Leaf["Bina İçi / Enkaz Yaprak Telefon (Betonarme BLE 45-65m)"]

    CandVeh -->|"Öncelik +40 (Tavan Anteni)"| Elect{"Ağ Geçidi Seçimi (Skor S)"}
    CandIoT -->|"Öncelik +20 (Sokak Bataryası)"| Elect
    CandPhone -->|"Donanım Sınıfı + RSRP + Pil"| Elect

    Elect -->|"Kazanan (Hop = 0)"| GW["Aktif Ağ Geçidi Küme Başı"]
    Elect -->|"Bastırılan Komşu"| SB["Standby Hazır Yedek"]

    Leaf -->|"84B E2EE (veya 4x21B Parçalama)"| Relay["Çoklu Sıçrama Rölesi (Telefon / IoT, Anahtarsız)"]
    Relay --> GW
    Leaf -->|"Doğrudan Betonarme Kaçışı"| GW

    GW -->|"Çoklamalı Paket (~2.9 KB / 1 RRC)"| Backhaul["Çalışan Operatör / LTE-M / Faz-3 Uydu NTN"]
    Backhaul --> Cloud["Kriz Alım API & Kurtarma Dağıtım Haritası"]
```

**Ağ Geçidi Uygunluk Skoru:**

$$S = w_{\text{veh}} \cdot I_{\text{veh}} + w_{\text{iot}} \cdot I_{\text{iot}} + 45 \cdot \text{RSRP}_{\text{norm}} + 0.35 \cdot B_{\%} + w_{\text{tier}} + w_{\text{sat}}$$

Burada `w_veh = 40` (tavan *shark-fin* MIMO anteni ile `+%18` kule erişimi ve `12V/EV` bataryalı park halindeki bağlı araç TCU), `w_iot = 20` (bataryalı e-scooter / güneş panelli sokak IoT), `RSRP_norm` *yalnızca* 20 baytlık bulut yoklaması başarılı olduktan sonra geçerlidir, `B% >= 18` kişisel SOS pil ömrünü korur, `w_tier ∈ {18, 9, 2}` akıllı telefon modem/termal payını yansıtır ve `w_sat = 35` Faz-3 açık hava Uydu-NTN yedeklemesini (`%8` amiral gemisi) etkinleştirir.

### 84-Bayt v2 Çerçeve Düzeni (Anahtarsız Röle Hop Artırımı)

```text
Ofset:   0       1..8              9               10..13         14..67                 68..83
        +-------+-----------------+---------------+--------------+----------------------+------------------+
Alan:   |ver|urg| ephemeral_id    | pil | hop*    | timestamp    | ciphertext_54        | auth_mac_16      |
Boyut:  |  1 B  |      8 B        |      1 B      |     4 B      |        54 B          |      16 B        |
        +-------+-----------------+---------------+--------------+----------------------+------------------+
Doğr.:  |<------------------- HMAC-SHA256 girişi (byte[9] & 0xF0 ile maskeli) --------->|<- kısalt. imza ->|
                                      *anahtarsız ara röleler artırabilir (0..15)
```

Diller arası deterministik referans test vektörleri (`hop++` ve bit bozulması reddi dahil): [`test-vectors/imdat84_v2_vectors.json`](test-vectors/imdat84_v2_vectors.json).

---

## 3. Mevcut Sistemlerle Karşılaştırma Matrisi

| Sistem / Standart | Mekanizma | Güçlü Yönü | İmdat84'ün Kapattığı Boşluk |
| :--- | :--- | :--- | :--- |
| **3GPP ProSe / U2N Relay** (Rel-13..18) | `PC5` sidelink röle UE | Resmi telekom standardı | Operatör çekirdeği ve modem desteği ister; rakip operatörler arası köprü ve araç/e-scooter rölesi sunmaz |
| **`00000JAPAN`** | Operatörler açık Wi-Fi SSID açar | Sıfır ayarlı erişim noktası | Yalnızca sokak AP'leri; şifresizdir; QoS süzmesi yoktur |
| **Serval Mesh / Bridgefy** | Uygulama katmanı BLE / Wi-Fi Direct | Sahada denenmiş off-grid mesajlaşma | Ön kurulum zorunluluğu; OS RRC fırtınasını bastıramaz |
| **Project OWL / Meshtastic** | Özel güneş enerjili LoRa donanımı | Kilometrelerce şebekesiz menzil | Sivillerin yanında taşımadığı harici LoRa cihazı gerektirir |
| **Android Uydu SOS (NTN)** | Doğrudan uydu acil durum akışı | %100 karasal çöküşte çalışır | Bina içi/enkazda çalışmaz; 3. parti HTTP toplu aktarımına açık değildir |
| **İmdat84 (Bu RFC)** | OS Radio Diet + `BLE 5 Coded PHY` + `84B E2EE` + Araç TCU / Sokak IoT | Sıfır ek donanım; bataryalı dış düğümler | Sinyal bastırma, betonarme yönlendirme, operatör köprüsü ve DTN'i birleştirir |

---

## 4. Tarafsız Gece Depremi Monte Carlo Bulguları (`n = 20`, `seed = 42`)

`1200m × 1200m` bitişik nizam 16 konut bloğunda (`200` Android telefon, **`%65` bina içi / `%35` açık hava** gece depremi dağılımı, bina içinde `45–65 m` betonarme zayıflamalı BLE kaçış menzili vs dışarıda `95–185 m`, `12` park halindeki bağlı araç `210 m` BLE / `+%18` MIMO kule erişimi, `8` bataryalı sokak IoT `140 m` BLE, `3` operatörlü `9` baz istasyonu, eşit RF fiziği ve adil Baseline Uydu NTN, sıçrama başına `%4` kayıp, *tüm* hücresel geçitler için canlılık yoklaması RRC sayımı ve `12.` adımda telefon geçitlerinin `%50`'sini + sokak geçitlerinin `%10`'unu devre dışı bırakan arıza testi):

| Metrik | Geleneksel Şebeke (Baseline) | İmdat84 (Önerilen) | İyileşme |
| :--- | :---: | :---: | :---: |
| **Genel SOS / Durum Ulaşımı** | `%31.86` (SS `14.60`) | **`%88.78`** (SS `14.71`) | **`+56.92 puan`** (Welch `t=12.280`, Eşl. `t=23.442`, Wilcoxon `W=0`, `p < 0.0001`) |
| **Birincil SOS Ulaşımı** | `%32.12` | **`%90.25`** | **`+58.13 puan`** |
| **Tepe Anlık RRC / Adım** | `44.40` (SS `13.20`) | **`13.25`** (SS `2.05`) | **`-%70.16`** (Welch `t=10.431`, `p < 0.0001`) |
| **Tek Kule Tepe RRC** | `21.50` | **`5.65`** | **`-%73.72`** |
| **Toplam RRC Denemesi (30 Adım)** | `723.75` (SS `370.88`) | **`97.40`** (`26.70` yoklama dahil) | **`-%86.54`** (Welch `t=7.540`, `p < 0.0001`) |
| **Kule Aşırı Yüklenme Adımı** | `14.30` | **`0.00`** | **%100 sıfırlandı** |
| **Ayrık Kanal Dağılımı (`249.95` pkt/koşum)** | Uydu NTN dahil | Araç TCU **`121.25`** + Tel GW **`102.65`** + Sokak IoT **`16.00`** + Uydu **`10.05`** | Çift sayım sıfır |
| **Çapraz Operatör Kurtarılan (Üst Küme)** | `0` | **`171.10 / koşum`** | Çalışan operatör / NTN köprüsü |
| **Kısmi Yayılım (%50 Karma Filo)** | `%31.86` | **`%54.48`** | **`+22.62 puan`** (`-%28.38` tepe RRC, `-%40.00` toplam) |

**Sokak Rölesi Ablasyonu (`0 → 30` düğüm):** `0` araç/IoT ile ulaşım `%83.45` olup sivil telefonlar `224.15` paket/koşum taşır. `12 araç + 8 sokak IoT` eklendiğinde ulaşım **`%88.78`'e** (`18+12` düğümde **`%89.23`**) yükselir ve sivil telefonlardaki ağ geçidi pil yükü **`%54–%59` azalır** (`224.15 → 102.65 / 91.45`).

Detaylar: [`docs/CONCEPT_AND_ARCHITECTURE_TR.md`](docs/CONCEPT_AND_ARCHITECTURE_TR.md) · [`docs/HARDWARE_CHIPSET_OFFLOAD_MATRIX.md`](docs/HARDWARE_CHIPSET_OFFLOAD_MATRIX.md) · [`docs/RFC_IMDAT84_ARCHITECTURE_EN.md`](docs/RFC_IMDAT84_ARCHITECTURE_EN.md).

---

## 5. İş Birliği ve Katkı Çağrısı

- **Android / AOSP ve Kısa Menzil Radyo Mühendisleri:** Betonarme enkazda `BLE 5.0 Coded PHY (S=8)` vs `4×21B` parçalama ve `Wi-Fi Aware` kıyaslamaları.
- **Otomotiv Telematiği / AAOS ve Mikromobilite Ekipleri:** `112 eCall / TCU` (`SA515M/SA525M`, `NXP KW45/NCJ29D6`) ve paylaşımlı e-scooter filoları (`nRF52840 + Quectel BG95 LTE-M`) için acil durum röle yazılımları.
- **Kriptografi ve Suistimal Önleme İncelemecileri:** `84-bayt` v2 `Encrypt-then-MAC` maskeleme değişmezinin ve üretim `X25519 + HKDF-SHA256 + AES-256-GCM` + donanım doğrulama profilinin denetimi.
- **Telekom ve Afet Araştırmacıları:** 3GPP `ACB` / `eDRX` baseband uyumu ve yerel `eUICC` regülasyon modelleri.

Geri bildirim veya iş birliği için [Açık İş Birliği şablonu](.github/ISSUE_TEMPLATE/open_collaboration.md) üzerinden issue açabilir veya [`CONTRIBUTING.md`](CONTRIBUTING.md) dosyasını inceleyebilirsiniz.

---

## 6. Depo Yapısı

```text
├── LICENSE                                      # Apache License 2.0
├── NOTICE                                       # Atıf bildirimi (Apache-2.0 §4(d))
├── CITATION.cff                                 # GitHub akademik atıf meta verisi
├── CONTRIBUTING.md                              # Katkı ve iş birliği rehberi
├── README.md                                    # Türkçe birincil açık konsept merkezi (+ EN özet)
├── assets/
│   └── imdat84-logo.svg                         # İmdat84 vektör logosu
├── docs/
│   ├── CONCEPT_AND_ARCHITECTURE_TR.md           # Türkçe konsept ve mimari rehberi
│   ├── RFC_IMDAT84_ARCHITECTURE_EN.md           # İngilizce Mühendislik Tasarım Dokümanı / RFC
│   ├── HARDWARE_CHIPSET_OFFLOAD_MATRIX.md       # Telefon, Araç ve Sokak IoT Çip Matrisi
│   └── WIRE_PROTOCOL_84B_SPEC.md                # 84-Bayt v2 Encrypt-then-MAC Protokol Şartnamesi
├── test-vectors/
│   └── imdat84_v2_vectors.json                  # Diller arası deterministik referans test vektörleri
└── .github/ISSUE_TEMPLATE/
    └── open_collaboration.md                    # İş birliği, inceleme ve araştırma şablonu
```

---

## 7. English Summary

**İmdat84** is an open, Apache-2.0 licensed, **zero-trust 84-byte post-earthquake emergency mesh protocol** requiring zero extra consumer hardware. After major earthquakes, cellular networks collapse largely from `RACH/RRC` control-plane signaling storms, asymmetric carrier blackouts, and backhaul-cut "zombie towers." İmdat84 combines: (1) OS-level cellular signaling suppression (`Radio Diet`, keeping `112/911` voice untouched), (2) a `20-byte` end-to-end cloud liveness probe, (3) score-based election prioritizing **parked connected vehicles (`VEHICLE_TCU`: `112 eCall`, roof shark-fin MIMO, `12V/EV` battery)** and **battery-backed street IoT (`STREET_IOT`: e-scooters with `nRF52840 + LTE-M`)** over civilian phone batteries, and (4) an `84-byte` v2 `Encrypt-then-MAC` envelope supporting **keyless untrusted relay hop increments (`raw[9] & 0xF0`)** and `4×21B` legacy fragmentation.

In an unbiased 20-run night-quake simulation (`1200m × 1200m`, `65%` indoor, concrete-attenuated BLE `45–65m`, `12` vehicles + `8` street IoT, tick-12 failover), SOS delivery rose from **`31.86%` to `88.78%`** (`+56.92 pp`, `p < 0.0001`), peak tower RRC dropped **`70.16%`**, total RRC attempts dropped **`86.54%`**, tower overload dropped **`14.30 → 0.00`**, and parked vehicles/street IoT offloaded `54%–59%` of civilian phone gateway burden. Full English RFC: [`docs/RFC_IMDAT84_ARCHITECTURE_EN.md`](docs/RFC_IMDAT84_ARCHITECTURE_EN.md) · Wire Spec: [`docs/WIRE_PROTOCOL_84B_SPEC.md`](docs/WIRE_PROTOCOL_84B_SPEC.md) · Golden Test Vectors: [`test-vectors/imdat84_v2_vectors.json`](test-vectors/imdat84_v2_vectors.json).

## Lisans ve Atıf / License & Citation

Bu şartname ve dokümantasyon seti **[Apache License, Version 2.0](LICENSE)** ile lisanslanmıştır. Mimariden yararlanırken [`NOTICE`](NOTICE) dosyasındaki atfı koruyabilir veya [`CITATION.cff`](CITATION.cff) üzerinden GitHub **"Cite this repository"** düğmesini kullanabilirsiniz.
