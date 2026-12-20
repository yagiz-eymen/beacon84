# AEMG Açık Mimari ve Afet İletişimi Konsept Rehberi (Türkçe)

Bu doküman, **Android Emergency Mesh Gateway (AEMG)** fikrinin arkasındaki temel sorunu, **ev PC'si olmadan** yalnızca bataryalı dış mekan düğümleriyle (**park halindeki bağlı araçlar + sokak IoT cihazları + telefonlar**) kurulan çözüm mimarisini ve açık iş birliği çağrısını özetler. Tüm dokümanlar **Apache-2.0** lisansı altında açıktır.

---

## 1. Depremden Sonra İletişim Neden Kilitlenir?

1. **Sinyal Fırtınası (`RACH / RRC` Tıkanması):** Herkes aynı anda arama/konum yolladığında ayakta duran kuleler veri kapasitesinden önce *kontrol düzleminde* kilitlenir. **2019 Silivri M5.8**'de fiziksel kule yıkımı olmadığı hâlde 27 saate varan kesintiler yaşandı; **6 Şubat 2023** BTK/m-TOD verilerinde bölgedeki kulelerin **%72,5'i** fiziksel olarak ayaktaydı.
2. **Zombi Baz İstasyonları:** Fiberi kopmuş ama aküsü süren kuleler ekranda "çekiyor" görünür.
3. **Asimetrik Operatör Çöküşü:** Bir operatör kesikken aynı sokaktaki diğer operatör çalışıyor olabilir.

Afet tıbbı literatürü (**Macintyre vd., 2006**; WHO, FEMA, UN INSARAG), ilk 24 saatte canlı kurtarmaların yaklaşık **%85–90'ının** çevredeki komşular tarafından gerçekleştirildiğini gösterir.

---

## 2. Neden Ev PC Rölesi Çıkarıldı? Neden Araç & Sokak IoT?

- ❌ **Çıkarılan Mantıksız Varsayımlar:** Şebeke elektriği kesildiğinde UPS'siz ev fiber ONT'si, Wi-Fi modem ve akıllı ev cihazları ilk saniyede kapanır; sokaktaki yabancılar şifreli ev ağına bağlanamaz. Ayrıca betonarme enkaz altında 2.4 GHz BLE sinyali `195m` değil **`45–65m`** civarında kaçış sağlar.
- ✅ **Park Halindeki Bağlı Araçlar (`VEHICLE_TCU`):** 2018 sonrası tüm yeni araçlarda `112 eCall` hücresel telematik modülü zorunludur. Tavan üstü **shark-fin MIMO anten** (`+18%` kule menzili), `12V (600–960 Wh)` / `EV (50–88 kWh)` batarya, park halinde düşük güçlü `BLE 5.x` dijital anahtar çipi (`NXP KW45 / NCJ29D6`) ve yerel BTK uyumlu eUICC profili ile en güçlü sokak ağ geçididir.
- ✅ **Bataryalı Sokak IoT (`STREET_IOT`):** Paylaşımlı e-scooter filoları (`Nordic nRF52840` BLE + `Quectel BG95/BG77` LTE-M/NB-IoT + `350–550 Wh` lityum batarya) ve güneş panelli belediye direkleri.

---

## 3. Gerçekçi Gece Depremi Simülasyon Bulguları (`n = 20`, `seed = 42`)

`1200m × 1200m` bitişik nizam 16 konut bloğunda, **`%65` bina içi / `%35` açık hava** gece depremi dağılımı, betonarme sönümlemeli BLE (`45–65m` bina içi / `95–185m` açık hava), 200 telefon, **12 bağlı araç**, **8 sokak IoT** ve **0 ev PC'si** ile:

- **Mesaj Ulaşım Oranı:** `%31.86 → %88.78` (**`+56.92 puan`**, `p < 0.0001`; Birincil SOS **`%90.25`**)
- **Tepe RRC Yükü:** `44.40 → 13.25` (**`-%70.16`**) · Tek kule: `21.50 → 5.65` (**`-%73.72`**)
- **Toplam RRC Denemesi (30 adım):** `723.75 → 97.40` (**`-%86.54`**, `26.70` canlılık yoklaması dahil)
- **Kule Aşırı Yük Adımı:** `14.30 → 0.00` (**%100 sıfırlandı**)
- **Ayrık Kanal Dağılımı (`249.95` pkt/koşum):** Araç TCU **`121.25`** + Telefon GW **`102.65`** + Sokak IoT **`16.00`** + Uydu NTN **`10.05`** (sıfır çift sayım)
- **Operatör Köprüsü (Üst Küme):** `171.10 / koşum`
- **%50 Kısmi Yayılım:** `%31.86 → %54.48` (**`+22.62 puan`**, `-%28.38` tepe RRC, `-%40.00` toplam RRC)
- **Ablasyon (`0 → 30` sokak rölesi):** Araç ve IoT sayısı arttıkça ulaşım `%83.45 → %89.23`'e çıkar ve sivil telefonlardaki ağ geçidi yükü **`%54–%59` azalır** (`224.15 → 102.65 / 91.45`).

Ayrıntılı donanım çip matrisi: [`HARDWARE_CHIPSET_OFFLOAD_MATRIX.md`](HARDWARE_CHIPSET_OFFLOAD_MATRIX.md) · İngilizce RFC: [`RFC_AEMG_ARCHITECTURE_EN.md`](RFC_AEMG_ARCHITECTURE_EN.md).
