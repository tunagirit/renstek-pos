# Değişiklik Günlüğü

## [1.0.1] – 2026-12-14

### Eklenenler
- **Uygulama olarak yükleme (PWA):** Kasa bilgisayarına veya tablete Chrome / Edge üzerinden uygulama olarak yüklenir (üst çubukta **Yükle** düğmesi); kendi penceresinde, tam ekran açılır
- **Çevrimdışı açılış:** uygulama bir kez açıldıktan sonra internet ya da sunucu bağlantısı olmadan da açılır; bağlantı gelince en güncel sürüm kendiliğinden yüklenir
- Uygulama simgeleri (192, 512 px ve Android için uyarlanabilir simge)

### Düzeltmeler
- Sürüm yükseltmelerinde kayıtlı adisyonlar ve ayarlar artık sıfırlanmıyor (veri biçimi sürümü uygulama sürümünden ayrıldı)

## [1.0.0] – 2026-12-14

İlk sürüm.

### Eklenenler
- **Renstek Server ile yerel ağda çalışma:** [Renstek Server](https://github.com/tunagirit/renstek-server) (ör. Raspberry Pi) üzerinden açıldığında veriler sunucuda saklanır ve cihazlar arasında anında eşitlenir; bağlantı koparsa değişiklikler cihazda bekler
- Restoran, Lobi Bar, Havuz Bar ve Oda servisi satış noktaları
- Canlı masa planı, adisyon açma, masa taşıma, kişi sayısı, hesap isteği
- Ürün ızgarası, kategori ve arama, mutfak notu, mutfağa gönderme, indirim, ara hesap
- Nakit (para üstü), kart, odaya yaz; eşit bölme ve parçalı ödeme; fiş yazdırma
- Günün açık ve kapanmış adisyonları, iptal
- Satış raporu, X raporu ve Z (gün sonu) raporu
- Menü, fiyat, kategori ve KDV yönetimi
- **Renstek PMS bağlantısı:** odaya yazılan harcamalar misafirin rezervasyonuna ve bakiyesine işlenir
- **Renstek POSM bağlantısı:** garson telefonundan gelen masa ve siparişler anında görünür
- Açık ve karanlık tema
