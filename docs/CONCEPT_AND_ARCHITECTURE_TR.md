# AEMG Açık Mimari ve Afet İletişimi Konsept Rehberi (Türkçe)

Bu doküman, **Android Emergency Mesh Gateway (AEMG)** fikrinin arkasındaki temel sorunu, çözüm mimarisini, gizlilik yaklaşımını ve bu açık önerinin başka projelerde nasıl kullanılabileceğini sade bir dille özetler. Tüm dokümanlar **Apache-2.0** lisansı altında açık olarak paylaşılmıştır.

---

## 1. Depremden Sonra İletişim Neden Kilitlenir?

Büyük depremlerden hemen sonra yaşanan kesintiler yalnızca yıkılan baz istasyonlarından kaynaklanmaz. Gerçek afet verileri üç temel problemi aynı anda gösterir:

1. **Sinyal Fırtınası (RACH / RRC Tıkanması):** Herkesin göndermek istediği ilk mesaj aslında birkaç düzine byte'lık *"İyiyim / Konumum"* bilgisidir; ancak milyonlarca telefon aynı anda sesli arama ve yeniden bağlanma isteği yolladığında ayakta duran kuleler veri kapasitesinden çok önce *kontrol düzleminde* kilitlenir.
   - **2019 İstanbul Silivri (M5.8):** Hiçbir kule yıkılmadığı hâlde salt trafik/sinyal yoğunluğundan TT Mobil'de ~27 saat, Vodafone'da ~1.75 saat, Turkcell'de ~1.25 saat kesinti yaşandı.
   - **6 Şubat 2023 Depremleri:** BTK/m-TOD verilerine göre 10 ildeki 8.900 baz istasyonunun 2.451'i devre dışı kaldı; yani bölgede kulelerin **%72,5'i fiziksel olarak ayaktaydı**. Kesintilerin ana nedeni enerji/jeneratör bitmesi ve arka hat kopmasıydı (Hatay ve Maraş merkezlerinde %50'yi aştı).
2. **Zombi Baz İstasyonları:** Fiber bağlantısı kopmuş ama bataryası henüz bitmemiş kuleler ekranda "çekiyor" görünür. Standart telefonlar bu ulaşılamaz kulelere boşuna bağlanmaya devam eder.
3. **Asimetrik Operatör Çöküşü:** Farklı operatörlerin fiber halkaları ve güç yedekleri farklı binalardadır. Bir sokakta A operatörü tamamen kesikken birkaç yüz metre ötede C operatörü veya fiber internetli bir ev bilgisayarı çalışıyor olabilir.

Afet tıbbı literatürü (**Macintyre vd., 2006**; WHO, FEMA, UN INSARAG), **ilk 24–72 saatin** hayati olduğunu ve ilk 24 saatte canlı kurtarmaların yaklaşık **%85–90'ının** çevredeki insanlar tarafından gerçekleştirildiğini vurgular.

---

## 2. AEMG Fikrinin 6 Temel Taşı

Ekstra telsiz, LoRa cihazı veya anten gerektirmeden mevcut telefonları ve ev/ofis bilgisayarlarını birleştiren açık mimari şu altı ilkeye dayanır:

1. **OS Düzeyinde Sinyalizasyon Diyeti (Radio Diet):** Doğrulanmış büyük bir sarsıntı sonrasında uç telefonlar gereksiz hücresel yeniden bağlanma denemelerini baskılar (`112`/`911` gibi acil sesli aramalar her zaman açık bırakılır) ve kısa menzilli `BLE 5.0 / Wi-Fi Aware` ağına geçer.
2. **20-Byte Gerçek Çıkış Testi:** Aday ağ geçitleri yalnızca radyo sinyaline değil, buluta gerçekten ulaşıp ulaşamadığına bakar. Böylece fiberi kopmuş *zombi kuleler* elenir.
3. **Puan Tabanlı Süper-Düğüm Seçimi ve Mekansal Bastırma:** Her mahallede 30 telefonun aynı anda Gateway olup kanalı tıkamaması için tek bir öncü düğüm (`score S`) seçilir; güçlü komşular sessiz **Standby (Yedek)** olarak bekler.
4. **Operatör Köprüsü, Sabit PC Rölesi ve Uydu Çoklama:** Hattı çöken telefonlar `1–4` sıçrama ile *herhangi bir* çalışan operatördeki Gateway'e, izin vermiş sabit fiberli bir PC'ye (yalnızca kriz sunucusu adreslerine açık sıkı güvenlik duvarıyla) veya açık alandaki uydu destekli bir cihaza ulaşır. 35 telefonun 35 ayrı RRC oturumu açması yerine **tek oturumda** toplu paket (`35 × 84 B ≈ 2.9 KB`) iletilir.
5. **84-Byte Mühürlü Zarf (Sıfır Güvenli E2EE):** Her mesaj telefondan çıkmadan şifrelenir. Ara röle telefonlar içeriği göremez; yalnızca anahtar gerektirmeyen `hop_count` alanını `1` artırıp iletir. Teknik ayrıntı: [`WIRE_PROTOCOL_84B_SPEC.md`](WIRE_PROTOCOL_84B_SPEC.md).
6. **Otomatik Devralma (Failover) ve DTN Adaları:** Öncü cihazın şarjı `%18`'in altına düşerse veya kapanırsa yedek düğüm devralır. Tamamen kopuk kümeler şifreli paketleri kendi içinde saklar (`Store-and-Forward DTN`) ve yakınından geçen ilk kurtarma ekibi, araç veya İHA ile canlı ağa aktarır.

---

## 3. Simülasyon Bulguları Özeti (`n = 20`, `seed = 42`)

2000m × 2000m kentsel alanda, 200 Android cihaz, 8 aktif sabit PC, 3 operatöre ait 9 kule ve eşit RF fiziğiyle yapılan 20 koşumluk doğrulamada:

- **Mesaj Ulaşım Oranı:** `%31.15 → %97.56` (**+66.41 puan**, `p < 0.0001`)
- **Tepe RRC Yükü:** `38.80 → 13.75` (**-%64.56**)
- **Toplam RRC Denemesi (30 adım):** `612.45 → 89.25` (**-%85.43**)
- **Kule Aşırı Yük Adımı:** `7.90 → 0.00` (**%100 sıfırlandı**)
- **%50 Kısmi Yayılım (Karma Filo):** `%31.15 → %56.30` (**+25.15 puan**)
- **Failover Kurtarması (12. adımda %50 Gateway kesintisi):** Ortalama `7.85` yedek düğüm terfi etti ve `77.45` ek paket teslim edildi.

İngilizce tam mühendislik RFC dokümanı: [`RFC_AEMG_ARCHITECTURE_EN.md`](RFC_AEMG_ARCHITECTURE_EN.md).

---

## 4. Bu Fikir Başka Hangi Alanlarda İşe Yarar?

Apache-2.0 lisansı sayesinde herkes bu mimariyi veya 84-byte paket yapısını özgürce alıp geliştirebilir:

- **Arama-Kurtarma İHA / Drone Kuryeleri:** Tamamen izole enkaz adalarından şifreli `84-byte` konum paketlerini uçuş sırasında toplayıp en yakın canlı Gateway'e aktarmak.
- **Belediye / Kampüs / Yurt Afet Ağları:** Sabit fiber internetli binalardaki cihazlara yalnızca acil durum paketlerini geçiren güvenli röle modu kazandırmak.
- **Tünel, Maden ve Kırsal Off-Grid Sistemler:** `LoRa` veya `BLE` köprüleriyle dar bantta yüksek doğrulamalı durum iletimi.
- **Açık Kaynak Kriz Haritalama Araçları:** Düşük bant genişliğinde kimlik sızdırmadan çalışan standart ikili veri formatı.

---

## 5. Yardım ve İş Birliği Çağrısı

Aşağıdaki başlıklarda katkı, eleştiri veya saha ölçümü paylaşmak isterseniz [Issue açabilirsiniz](../.github/ISSUE_TEMPLATE/open_collaboration.md):
- Gerçek cihazlarda `BLE 5.0 Extended Advertising` ve `Wi-Fi Aware` pil/menzil ölçümleri
- `84-byte` v2 paket yapısının kriptografik ve gizlilik denetimi (`X25519 + HKDF-SHA256 + AES-256-GCM`)
- 3GPP `ACB` / hücresel geri çekilme (backoff) ve `ProSe U2N` ile birlikte çalışma modelleri
- Daha gerçekçi şehir içi enkaz/bina sönümleme senaryoları
