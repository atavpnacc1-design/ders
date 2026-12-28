# Ders Kampı — Web/PWA sürümü

## İçerik
- `index.html`: Uygulama
- `manifest.webmanifest`: PWA kurulum tanımı
- `sw.js`: Çevrimdışı önbellek
- `apple-touch-icon.png`: Ana ekran simgesi

## Çalıştırma
1. Dosyaları aynı klasöre çıkar.
2. Bir statik hosting hizmetine yükle (ör. kendi hostingin).
3. Siteyi HTTPS üzerinden aç. Service Worker, PWA ve bildirimler için HTTPS gerekir (localhost geliştirme istisnası).
4. İlk açılışta sayfanın tamamen yüklenmesini bekle; daha sonra önbelleğe alınmış kaynaklarla çevrimdışı açılabilir.
5. iPhone Safari'de Paylaş > Ana Ekrana Ekle seçeneğiyle web uygulaması kısayolu oluştur.

## Önemli teknik sınırlar
- iOS Safari web uygulamaları gerçek WidgetKit ana ekran widget'ı oluşturamaz. Bu paket ana ekrana eklenebilen PWA sağlar; gerçek iOS widget için ayrıca yerel iOS uygulaması gerekir.
- Bildirim izni ve hatırlatma desteği tarayıcı/iOS sürümüne bağlıdır. Bu sürüm hatırlatmayı uygulama açıkken kontrol eder; kapalıyken zamanında teslim garantisi vermez. Arka plan push için Push API + HTTPS backend, abonelik saklama ve sunucu gönderimi gerekir.
- Veriler bu cihazın `localStorage` alanında tutulur; cihazlar arasında otomatik eşitlenmez. Kullanıcı JSON yedeği indirip geri yükleyebilir.
- Güvenlik: uygulama harici JS/CSS kütüphanesi yüklemez; kullanıcı metinleri HTML'e yazılırken escape edilir; yedek dosyası boyutu ve temel şeması kontrol edilir. Bu, sunucu güvenliği veya profesyonel penetrasyon testi yerine geçmez.

## Özellikler (20+)
1. Günlük soru hedefi
2. Ders bazlı doğru/yanlış takibi
3. Haftalık soru hedefi
4. Haftalık grafik
5. Ders bazlı doğruluk yüzdesi
6. Günlük çalışma serisi
7. Görev oluşturma
8. Görev tarihi seçme
9. Görev önceliği
10. Görev tamamlama/silme
11. Pomodoro sayaç
12. Mola sayacı
13. Odak oturumu kaydı
14. Deneme net hesaplama
15. Deneme geçmişi
16. Konu takip listesi
17. Aktif hatırlama kartları
18. Yanlış defteri
19. Takvim ve günlük geçmiş
20. Mini bilgi testi
21. Başarı rozetleri
22. Kişisel not defteri
23. JSON yedekleme/geri yükleme
24. CSV dışa aktarma
25. Açık/koyu tema
26. PWA ana ekrana ekleme
27. Service Worker çevrimdışı önbellek
28. Günlük bildirim hatırlatma (sayfa açıkken)

Bu sürümde hesap, sunucu tarafı kullanıcı veritabanı veya bulut eşitlemesi bulunmaz.
