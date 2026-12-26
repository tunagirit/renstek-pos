# Değişiklik Günlüğü

## [0.14.2] – 2026-12-26

### Değişenler
- **Yeni uygulama simgesi biçimi:** bütün Renstek uygulamalarının simgesi aynı yuvarlak köşeli biçimde

## [0.14.1] – 2026-12-26

### Düzeltmeler
- Masaüstü uygulamasında sağ tıklayınca tarayıcı (Microsoft Edge) menüsü açılmıyor. Yazı alanlarında kes, kopyala, yapıştır için kalır

## [0.14.0] – 2026-12-26

### Eklenenler
- **Renstek Launcher ile çalışma (Windows):** uygulama Launcher ile kurulduysa güncellemeyi Launcher yapar, uygulama içi "Güncelle" bildirimi çıkmaz. Launcher kaldırılırsa bildirim geri gelir. Doğrudan kurulan uygulamada değişiklik yok
- Launcher ile kurulan uygulama sunucu adresini ilk açılışta Launcher'dan alır

## [0.13.2] – 2026-12-26

### Değişenler
- **Yeni sürüm numarası:** uygulama artık yeni sıradaki numarasını gösteriyor. Yeni özellik yok

## [0.13.1] – 2026-12-26

### Değişenler
- **Yeni sürüm numaralarına hazırlık:** sürümler bundan sonra 0.1.0'dan başlayan sırayla numaralanacak. Uygulama bu sürümle yeni numaraları da güncelleme olarak tanır; bu yüzden bu sürümü atlamadan kurun

## [0.13.0] – 2026-12-15

### Eklenenler
- **Ingenico yazarkasa POS:** kurulumda Ingenico cihazı tanımlıysa kartla ödemede seçilebilir. Adisyonun tamamı mali fişe yazılır, kalan tutar karttan alınır; onaylanınca mali fiş cihazdan çıkar ve masa **Ödendi** olur
  - Daha önce alınan nakit ödemeler fişe nakit olarak yazılır
  - Cihaz cevap vermezse "Ödeme sonucu bilinmiyor" görünür; kasiyer cihaz ekranına bakıp **Ödeme alındı / Alınmadı** der

## [0.12.0] – 2026-12-15

### Eklenenler
- **Fiş yazıcısı:** kurulumda yazıcı tanımlıysa ara hesap, ödeme fişi, kişi fişi ve gün sonu raporu doğrudan kasadaki fiş yazıcısından çıkar; yazdırma penceresi açılmaz. Mutfak fişleri mutfak yazıcısına gider
- **Kartla ödeme POS cihazına:** Ödeme penceresinde kredi kartı seçilince ödeme cihazı seçilir
  - Klasik POS: tutar ekranda büyük görünür, cihaza girilir, sonuç **Onaylandı / Reddedildi** ile işaretlenir
  - Android POS: tutar cihazın ekranına gider; ödeme alınınca kasada kendiliğinden görünür
- Kartla ödenen (garson telefonundan ya da Android POS'tan) masalar yeşil **Ödendi** olarak görünür; kasada **Hesabı kapat** ile kapatılır
- Fişlerde işletme adı kurulumdan alınır, kart ödemesinde cihazın adı yazar

## [0.11.0] – 2026-12-15

### Eklenenler
- **Demo sürüm:** Renstek Server'da lisans yoksa uygulama demo olarak çalışır. Ekranın sol kenarında **DEMO** etiketi görünür; dokununca kalan gün ve sınırlar açılır
  - 30 günlük deneme; süre dolunca kayıtlar görüntülenebilir, yeni kayıt girilemez
  - En fazla 10 oda, 5 masa, 3 personel ve aynı anda 2 cihaz
  - Yazdırılan belgelerde "DEMO SÜRÜM — geçerli belge değildir" yazar
  - Yedek alma, dışa ve içe aktarma kapalıdır
  - Sınıra gelince "Tam sürüm için Renstek ile iletişime geçin" uyarısı çıkar
- Sunucuya lisans kodu girilince demo kısıtları kendiliğinden kalkar

## [0.10.0] – 2026-12-15

> Sürüm numaraları baştan sıralı hale getirildi (1.0.0 → 1.0.9 → 1.1.0 …). Bu sürüm önce v1.4.1 olarak yayımlanmıştı.

### Eklenenler
- **Yeni sürüm bildirimi her cihazda:** Renstek Server güncellenince açık ekranlarda (tarayıcı, ana ekran uygulaması, iPhone/iPad dahil) "Yeni sürüm yüklendi · **Yenile**" bildirimi çıkar; uzun süre açık kalan kasa ve telefonlar da yeni sürüme geçer
- Windows, macOS ve Linux uygulamasında sunucuda yeni kurulum dosyası varsa "**Güncelle**" bildirimi; uygulama kendini günceller
- **macOS:** güncelleme artık uygulamanın içinden kurulur; disk görüntüsünü açıp sürüklemek gerekmez
- **Linux (deb):** güncelleme sistemin yönetici şifresi penceresiyle uygulamanın içinden kurulur
## [0.9.0] – 2026-12-15

### Eklenenler
- **macOS ve Linux uygulamaları:** Renstek POS artık Windows'un yanında macOS (`renstek-pos-<sürüm>-macos.dmg`, Apple Silicon ve Intel) ve Linux (`-linux.AppImage`, `-linux.deb`) için de kurulur. Hepsi sunucunun ana sayfasındaki **Cihaz uygulamaları** bölümünden indirilir; macOS ve Linux (AppImage) uygulaması da **Yeni sürüm bulundu** deyip kendini günceller

## [0.8.0] – 2026-12-15

### Eklenenler
- **Uygulama içinden güncelleme:** sunucuya yeni sürüm gelince (sunucuda `update.sh`) uygulama açılışta **Yeni sürüm bulundu** der; **Güncelle** ile yeni kurulum indirilir, kendiliğinden kurulur ve Renstek POS yeniden açılır. Uygulama açıkken de yarım saatte bir denetlenir, üstte bildirim çıkar
- **Sunucu** → **Güncellemeleri kontrol et**

## [0.7.0] – 2026-12-15

### Eklenenler
- **Porsiyon:** ana yemek, başlangıç ve kahvaltı ürünleri **yarım, 1,5 ve 2 porsiyon** satılabilir. Satırdaki **½ Porsiyon** düğmesiyle seçilir, fiyat porsiyona göre hesaplanır; birden fazla adetli satırda yalnızca 1 adedin porsiyonu değiştirilebilir. Porsiyon mutfak fişinde ve fişte yazar, işlem kayıtlarına işlenir
- Menü → ürün düzenlemede **Porsiyon seçimi** açılıp kapatılabilir
- **Windows uygulaması:** `renstek-pos-<sürüm>-setup.exe` ile Renstek POS kendi uygulaması olarak kurulur (Rust/Tauri). İlk açılışta sunucu ağda otomatik aranır ya da IP adresi yazılır; adres saklanır, sonraki açılışlarda doğrudan bağlanır. Dosya Renstek Server ana sayfasındaki **Cihaz uygulamaları** bölümünden indirilebilir
- Uygulamanın içinde üstte **Sunucu** düğmesi: bağlı sunucuyu değiştirir

## [0.6.0] – 2026-12-15

### Eklenenler
- **Kişilere yazma:** adisyondaki **Kişilere ayır** ile isim eklenir (ya da kişi sayısı kadar "Kişi 1, Kişi 2…" oluşturulur). Seçili kişiye dokununca yeni ürünler o kişiye yazılır; var olan bir ürün **Kişi** düğmesiyle başka kişiye aktarılır, birden fazla adetli üründe yalnızca 1 adedi ayrılabilir. Kişiye yazılmayan ürünler ortaktır
- **Kişi kişi ödeme:** ödeme penceresinde **Kişi kişi** seçilince her kişinin payı (kendi ürünleri + ortak ürünlerin eşit payı, indirim ve servis dahil) listelenir; kişi seçilip tahsil edilir, ödeyenler işaretlenir, son kişi kuruş farkını öder. Her kişiye ayrı **kişi fişi** basılabilir
- **Eşit böl:** hesap istenen sayıda kişiye eşit bölünür; kaçıncı payın ödendiği görünür, son pay kalanın tamamıdır
- Ara hesap ve fişte ürünler kişilere göre gruplanır; mutfak fişinde ürünün kime ait olduğu yazar

## [0.5.0] – 2026-12-15

### Eklenenler
- **Renstek Server kurulumu:** sunucudan açıldığında satış noktaları, alanlar, masalar ve garsonlar sunucudaki işletme kurulumundan gelir; kurulum değişince sayfa yenilemeden güncellenir. Ayarlar'da **İşletme kurulumu** kartından kurulum sayfası açılır
- **Ek masa:** Masalar sayfasındaki **Ek masa** düğmesiyle isim (ör. "Bahçe 1") ve kişi sayısı verilerek anında yeni masa açılır; alan seçilebilir. **Geçici** masalar hesap kapanınca kendiliğinden kalkar, kalıcı olanlar aynı pencereden kaldırılır
- Yalnızca restoran olarak kurulan işletmelerde **Odaya yaz** ve PMS bağlantısı gizlenir

### Düzeltilenler
- Masası olmayan satış noktasında doluluk oranı "%NaN" görünüyordu

## [0.4.1] – 2026-12-14

### Düzeltilenler
- **Yükleme penceresi düzeltmesi artık hemen geçerli:** önceki sürümde düzeltilen “her tıklamada yükleme penceresi açılması” sorunu, tarayıcının önbelleğindeki eski dosya yüzünden bazı bilgisayarlarda sürmeye devam ediyordu. Uygulama dosyaları artık her açılışta önce ağdan alınır (bağlantı yoksa önbellekten), güncellemeler ilk açılışta gelir

## [0.4.0] – 2026-12-14

### Eklenenler
- **Telefondan gelen siparişlerin mutfak fişi:** garson telefonundan (Renstek POSM) mutfağa gönderilen siparişler de kasadan otomatik olarak mutfak fişine basılır. Aynı anda birkaç masadan gelen siparişler tek seferde, her masa ayrı fiş olarak yazdırılır; kasa kapalıyken gelen siparişler kasa açılınca basılır
- **Mutfak yazıcısı cihaz ayarı:** Ayarlar'daki **Mutfak fişi bu cihazdan basılsın** artık cihaza özeldir; yazıcıya bağlı tek bir kasada açık tutulur, diğer kasalarda kapatılır. Böylece aynı fiş iki kez basılmaz

### Düzeltilenler
- **Tarayıcıda kullanım:** sayfa tarayıcıda açıldığında hangi düğmeye basılırsa basılsın uygulamayı yükleme penceresi açılıyordu; artık yalnızca **Yükle** düğmesi yükleme penceresini açar. Yüklemek isteğe bağlıdır, uygulama tarayıcıda da normal çalışır

## [0.3.0] – 2026-12-14

### Eklenenler
- **Çeşit seçimi:** çeşidi seçilmesi gereken ürünlerde (ör. dondurma aroması, Türk kahvesi şekeri) ürüne dokununca ekranın ortasında, arkası bulanık bir seçim penceresi açılır; seçim zorunludur, birden fazla çeşit seçilebilen ürünlerde üst sınır vardır
- **Malzeme çıkarma:** hamburger gibi ürünler yine tek dokunuşla eklenir; adisyondaki satırda **Malzeme** düğmesiyle malzemeler görünür, dokunulan malzeme çıkarılır (“Soğansız, turşusuz”). Birden fazla adet varsa yalnızca birine ya da hepsine uygulanabilir
- **Mutfak fişi:** mutfağa gönderirken çeşit, çıkarılan malzeme ve notlarla fiş yazdırılır (Ayarlar'dan kapatılabilir); adisyon menüsünden tekrar yazdırılabilir
- **Menü:** her ürün için çeşitler, en fazla seçilecek çeşit sayısı ve çıkarılabilir malzemeler düzenlenebilir
- Müşteri fişinde ve ara hesapta çeşit ve çıkarılan malzemeler görünür
- Hazır örnekler: dondurma, Türk kahvesi, kola (çeşit); cheeseburger, club sandviç, Sezar salata, ızgara köfte, pizza, menemen (malzeme). Mevcut menülere ilk açılışta eklenir, kayıtlı adisyonlar korunur

## [0.2.0] – 2026-12-14

### Eklenenler
- **Uygulama olarak yükleme (PWA):** Kasa bilgisayarına veya tablete Chrome / Edge üzerinden uygulama olarak yüklenir (üst çubukta **Yükle** düğmesi); kendi penceresinde, tam ekran açılır
- **Çevrimdışı açılış:** uygulama bir kez açıldıktan sonra internet ya da sunucu bağlantısı olmadan da açılır; bağlantı gelince en güncel sürüm kendiliğinden yüklenir
- Uygulama simgeleri (192, 512 px ve Android için uyarlanabilir simge)

### Düzeltmeler
- Sürüm yükseltmelerinde kayıtlı adisyonlar ve ayarlar artık sıfırlanmıyor (veri biçimi sürümü uygulama sürümünden ayrıldı)

## [0.1.0] – 2026-12-14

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
