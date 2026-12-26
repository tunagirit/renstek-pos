<p align="center">
  <img src="docs/afis.png" alt="Renstek POS">
</p>

<p align="center">
  <a href="https://tunagirit.github.io/renstek-pos/"><img src="https://img.shields.io/badge/▶_Live_demo-F26B1F?style=for-the-badge" alt="▶ Live demo"></a>
  &nbsp;
  <a href="https://github.com/tunagirit/renstek-pos/releases/latest"><img src="https://img.shields.io/badge/⬇_Download-111827?style=for-the-badge" alt="⬇ Download"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS-663399?style=for-the-badge&logo=css&logoColor=white" alt="CSS">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white" alt="Rust">
  <img src="https://img.shields.io/badge/Tauri-24C8DB?style=for-the-badge&logo=tauri&logoColor=white" alt="Tauri">
</p>

<p align="center">
  <a href="https://github.com/tunagirit/renstek-pos/releases/latest"><img src="https://img.shields.io/github/v/release/tunagirit/renstek-pos?label=version&color=F26B1F" alt="Latest version"></a>
  <img src="https://img.shields.io/badge/Windows_%7C_macOS_%7C_Linux_%7C_Web-455a64" alt="Windows | macOS | Linux | Web">
  <img src="https://img.shields.io/badge/license-All%20rights%20reserved-b71c1c" alt="All rights reserved">
</p>

<p align="center"><a href="#english">English</a> · <a href="#türkçe">Türkçe</a></p>

<p align="center">
  <img src="docs/pos-satis.png" width="49%" alt="Sales">
  <img src="docs/pos-masalar.png" width="49%" alt="Tables">
</p>

---

<a id="english"></a>

## 🇬🇧 English

### What is it?
**Renstek POS** is the till for the restaurant, lobby bar, pool bar and room service of a hotel running **[Renstek PMS](https://github.com/tunagirit/renstek-pms)**. Waiters take orders on their phones with **[Renstek POSM](https://github.com/tunagirit/renstek-posm)**; the orders show up here instantly and payment is taken at the till.

The demo opens with sample tables, open checks and today's sales. Data stays in your own browser.

### 🧩 Modules
| | |
|---|---|
| 🪑 **Tables** | Live table map per outlet and area with open amount, covers, waiter, time seated and bill requests; move tables; open an **extra table** with a name and seat count on the spot (temporary ones disappear when the bill is closed). |
| 🛒 **Sales** | Category and search based menu grid, quantities, **half, 1.5 and double portions**, kitchen notes, send to kitchen, discounts, pre-bill. |
| 🍦 **Options** | Required choices open in a centred pop-up (ice-cream flavours, coffee sugar); removable ingredients (“no onion”) per line; printed kitchen ticket — including orders sent from waiters' phones. |
| 💳 **Payment** | Cash with change, card, **charge to room**, partial payments, printable receipt. **Split the bill:** write items to guests by name within one check and take payment **person by person** (shared items are split equally, each guest can get their own receipt), or **split equally** into any number of shares. |
| 🏨 **PMS link** | “Charge to room” lists in-house guests from Renstek PMS and posts the charge to the guest's folio and balance. |
| 📱 **POSM link** | Tables opened and items sent from waiters' phones appear live, marked with the waiter's name. |
| 🧾 **Checks** | Open and closed checks of the day, receipt view, reprint and void. |
| 📈 **Reports** | Net sales, hourly sales, payment types, outlets, categories, best sellers, X and Z (end of day) reports. |
| 📦 **Menu** | Edit products, prices, categories, VAT rates, choices and removable ingredients; take items off sale. |

### ▶️ Live demo
**https://tunagirit.github.io/renstek-pos/**

<p align="center">
  <img src="docs/pos-rapor.png" width="49%" alt="Reports">
  <img src="docs/pos-adisyonlar.png" width="49%" alt="Checks">
</p>

### 📲 Install as an app
**Desktop app (Windows, macOS, Linux):** download `renstek-pos-<version>-setup.exe` (Windows), `-macos.dmg` (macOS) or `-linux.AppImage` / `-linux.deb` (Linux) from the Renstek Server home page (*Cihaz uygulamaları*) or from [Releases](https://github.com/tunagirit/renstek-pos/releases/latest) and install it (macOS: the first time, right-click the app → **Open**). On first start the app finds the server on the network by itself (*Ağda ara*) or you type its IP address; the **Sunucu** button at the top changes it later.

**Without installing:** Open it in **Chrome or Edge** and click the install icon in the address bar (or **Yükle** at the top): Renstek POS opens in its own window, like a desktop app.

### 🖨️ Kitchen printer
Turn on **Ayarlar → Mutfak fişi bu cihazdan basılsın** (Settings → print kitchen tickets from this device) on the one till connected to the printer (it's a per-device setting; leave it off on other tills). Orders sent from the till or from waiters' phones (POSM) are printed there automatically. For printing without the print dialog, start Chrome / Edge with `--kiosk-printing` and set the receipt printer as the default printer.

### 🖥️ Local server
Install **[Renstek Server](https://github.com/tunagirit/renstek-server)** on a small in-house server (mini PC, Raspberry Pi, Linux or Windows) and open the app from it: data is stored on the server and every device on the same Wi-Fi sees changes instantly.

Design your business on the server's **setup** page (`http://<server>:3000/kurulum`): outlets, tables and waiters are defined there and the app picks it up automatically.

---

<a id="türkçe"></a>

## 🇹🇷 Türkçe

### Nedir?
**Renstek POS**, **[Renstek PMS](https://github.com/tunagirit/renstek-pms)** kullanan bir otelin restoran, lobi bar, havuz bar ve oda servisi kasasıdır. Garsonlar siparişi telefondan **[Renstek POSM](https://github.com/tunagirit/renstek-posm)** ile alır; siparişler burada anında görünür, ödeme kasada alınır.

Demo; örnek masalar, açık adisyonlar ve günün satışlarıyla açılır. Veriler yalnızca senin tarayıcında saklanır.

### 🧩 Modüller
| | |
|---|---|
| 🪑 **Masalar** | Satış noktası ve alana göre canlı masa planı; açık tutar, kişi sayısı, garson, oturma süresi, hesap isteği; masa taşıma; isim ve kişi sayısıyla anında **ek masa** (geçici olanlar hesap kapanınca kalkar). |
| 🛒 **Satış** | Kategori ve aramalı ürün ızgarası, adet, **yarım, 1,5 ve 2 porsiyon**, mutfak notu, mutfağa gönderme, indirim, ara hesap. |
| 🍦 **Seçenekler** | Zorunlu çeşit seçimi ekranın ortasında açılır (dondurma aroması, kahve şekeri); satırdan malzeme çıkarma (“soğansız”); garson telefonundan gönderilenler dahil otomatik mutfak fişi. |
| 💳 **Ödeme** | Para üstüyle nakit, kart, **odaya yaz**, parçalı ödeme, yazdırılabilir fiş. **Hesap bölme:** bir adisyonda ürünleri isimle kişilere yazıp **kişi kişi** ödeme (ortak ürünler eşit bölünür, her kişiye ayrı fiş), ya da istenen sayıda kişiye **eşit bölme**. |
| 🏨 **PMS bağlantısı** | “Odaya yaz”, Renstek PMS'teki konaklayan misafirleri listeler; harcamayı misafirin folyosuna ve bakiyesine işler. |
| 📱 **POSM bağlantısı** | Garson telefonundan açılan masalar ve gönderilen ürünler garson adıyla anında görünür. |
| 🧾 **Adisyonlar** | Günün açık ve kapanmış adisyonları, fiş görüntüleme, tekrar yazdırma, iptal. |
| 📈 **Raporlar** | Net satış, saatlik satış, ödeme tipleri, satış noktaları, kategoriler, en çok satanlar, X ve Z (gün sonu) raporu. |
| 📦 **Menü** | Ürün, fiyat, kategori ve KDV oranlarını düzenleme; ürünü satışa kapatma. |

### 🛣️ Yol haritası
- Sunucu ile cihazlar arası gerçek zamanlı eşitleme (kasa, garson telefonları, mutfak ekranı)
- Mutfak / bar ekranı (KDS)
- Yazarkasa ve POS cihazı entegrasyonu
- Stok ve reçete takibi

### 📲 Uygulama olarak yükleme
**Masaüstü uygulaması (Windows, macOS, Linux):** `renstek-pos-<sürüm>-setup.exe` (Windows), `-macos.dmg` (macOS) ya da `-linux.AppImage` / `-linux.deb` (Linux) dosyasını Renstek Server ana sayfasından (*Cihaz uygulamaları*) ya da [Releases](https://github.com/tunagirit/renstek-pos/releases/latest) sayfasından indirip kurun (macOS'ta ilk seferde uygulamaya sağ tıklayıp **Aç** deyin). İlk açılışta uygulama sunucuyu ağda kendisi bulur (*Ağda ara*) ya da IP adresini yazarsınız; sonradan üstteki **Sunucu** düğmesiyle değiştirilir.

**Kurmadan:** **Chrome ya da Edge** ile açın, adres çubuğundaki yükle simgesine (veya üstteki **Yükle** düğmesine) tıklayın: Renstek POS masaüstü uygulaması gibi kendi penceresinde açılır.

### 🖨️ Mutfak yazıcısı
Yazıcıya bağlı **tek bir kasada** **Ayarlar → Mutfak fişi bu cihazdan basılsın** açık olsun (ayar cihaza özeldir; diğer kasalarda kapatın). Kasadan ya da garson telefonundan (POSM) mutfağa gönderilen siparişler bu kasadan kendiliğinden basılır. Yazdırma penceresi çıkmadan basması için Chrome / Edge'i `--kiosk-printing` ile başlatın ve fiş yazıcısını varsayılan yazıcı yapın.

### 🖥️ Yerel sunucu
**[Renstek Server](https://github.com/tunagirit/renstek-server)**'ı işletmedeki küçük bir sunucuya (mini PC, Raspberry Pi; Linux veya Windows) kurup uygulamayı oradan açın: veriler sunucuda saklanır, aynı Wi-Fi ağındaki tüm cihazlar değişiklikleri anında görür.

İşletmenizi sunucunun **kurulum** sayfasında (`http://<sunucu>:3000/kurulum`) tasarlayın: satış noktalarını, masaları ve garsonları oradan tanımlarsınız; uygulama kurulumu kendiliğinden alır.

### ▶️ Canlı demo
**https://tunagirit.github.io/renstek-pos/**

---

<p align="center">
  © 2026 Renstek · <b>All rights reserved / Tüm hakları saklıdır.</b><br/>
  The source is public for viewing only — see <a href="LICENSE">LICENSE</a>. · Kaynak kodu yalnızca incelenmek için açıktır — <a href="LICENSE">LICENSE</a>.
</p>
