# İmdat84'e Katkı Sağlama (Açık Mimari & RFC)

**İmdat84** projesini incelediğiniz için teşekkürler! Bu depo, Apache-2.0 lisanslı açık bir mimari önerisi ve mühendislik RFC'sidir — insani yardım, akademik araştırma veya işletim sistemi düzeyinde geliştirme için herkes eleştirebilir, genişletebilir, kıyaslayabilir ve uyarlayabilir.

## Nasıl Katkı Sağlayabilirsiniz?

1. **Protokol ve Radyo Varsayımlarını İnceleme**
   - `BLE 5.0 Extended Advertising`, `Wi-Fi Aware` veya `RACH/RRC` geri çekilme uyumundaki uç durumları paylaşın.
   - Gerçek bina içi/enkaz RF zayıflaması ölçümleri veya pil tüketim verileri ekleyin.
2. **Kriptografi ve Gizlilik Denetimi**
   - [`docs/WIRE_PROTOCOL_84B_SPEC.md`](docs/WIRE_PROTOCOL_84B_SPEC.md) içindeki `84-bayt` v2 `Encrypt-then-MAC` hop-maskeleme değişmezini inceleyin.
   - `X25519` çerçeveleme, geçici kimlik döndürme veya Sybil karşıtı donanım doğrulama önerileri sunun.
3. **Simülasyon ve Modelleme Geliştirmeleri**
   - Daha gerçekçi kentsel hareketlilik, bina engelleme, operatör bazlı kesinti profilleri veya 3GPP `ACB` kıyaslamaları önerin.
4. **Alanlar Arası Uyarlamalar**
   - Arama-kurtarma İHA'ları, belediye Wi-Fi röleleri, LoRa köprüleri veya kampüs acil durum uygulamaları için uyarlama fikirlerini paylaşın.

## Katılım Süreci

- [Açık İş Birliği şablonu](.github/ISSUE_TEMPLATE/open_collaboration.md) üzerinden yeni bir issue açın.
- Şartname düzenlemeleri için depoyu forklayın, değişiklikleri özlü ve hakemli/resmi kaynaklara dayalı tutarak Pull Request gönderin.
- Özellikle `BLE 5.0 Coded PHY` / `4×21B` parçalama testleri, otomotiv `112 eCall / TCU` gönüllü güvenlik incelemesi ve paylaşımlı e-scooter `LTE-M` röle modellemesi çok değerlidir.
- Katkıda bulunarak katkılarınızın **[Apache License, Version 2.0](LICENSE)** kapsamında lisanslanmasını kabul etmiş olursunuz.

## Temel Kurallar

- Tartışmaları yapıcı, teknik ve kanıta dayalı tutun.
- Kesinlikle kişisel veri, ticari sır veya doğrulanmamış afet istatistiği göndermeyin.
- Dış kurumlara veya kişilere istenmeyen `@mention` etiketlemeleri yapmayın; tekniğin kendisi konuşsun.
