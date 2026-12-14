# Erzincan Ses Ver: Vatandaş Paneli

Bu paket vatandaş uygulamasının kodudur. Belediye (yönetici) paneli aynı veriyi okuyup yazacak.

## Dosyalar
- `index.html`: Vatandaş uygulaması (Bildir / Harita / Bildirimlerim)
- `map.js`: Erzincan merkez haritası ve sokak adları (OpenStreetMap verisinden, © OpenStreetMap katkıcıları, ODbL)

`index.html` dosyasını tarayıcıda açınca uygulama örnek veriyle çevrimdışı demo modunda çalışır.

## Bildirim kaydı (`reports` koleksiyonu, her bildirim bir belge)

| Alan | Tür | Açıklama |
|---|---|---|
| `title` | metin | Kısa başlık (yapay zekâ önerir) |
| `cat` | metin | Kategori, ör. "Açık rögar / kanalizasyon" |
| `urgency` | metin | `Kritik` / `Yüksek` / `Orta` / `Düşük` |
| `unit` | metin | Görevli birim (yönetici değiştirebilir) |
| `aiUnit`, `why` | metin | Yapay zekânın önerdiği birim ve gerekçesi |
| `life` | evet/hayır | Hayati tehlike (Afet Modu'nda en üste çıkar) |
| `status` | metin | `Alındı` → `Ekip yolda` → `Çözüldü` |
| `count` | sayı | Aynı sorunu bildiren kişi sayısı |
| `lat`, `lon` | sayı | Konum (WGS84) |
| `locSrc`, `locAcc` | metin, sayı | Konum kaynağı: `gps` / `harita` / `mahalle`; GPS hassasiyeti (m) |
| `mahalle`, `adres`, `adresNotu` | metin | Mahalle, adres (otomatik ya da vatandaşın yazdığı), vatandaşın yer tarifi |
| `adresKaynak` | metin | `otomatik` (haritadan/GPS'ten bulundu) ya da `elle` (vatandaş yazdı) |
| `medya` | liste | `{id, url, tur: "foto" or "video", asama?: "sonra"}`: `asama` yoksa "önce" fotoğrafıdır |
| `onay` | nesne | `{evet, hayir}`: "Gerçekten çözüldü mü?" cevap sayıları |
| `dogrulandi` | evet/hayır | Vatandaş çözümü onayladı |
| `itiraz` | sayı | Vatandaşın "hâlâ duruyor" deme sayısı |
| `notes` | liste | `{t, text}`: her vatandaşın anlattığı |
| `hist` | liste | `{s, t}`: durum geçmişi (`s` durum, `t` zaman) |
| `created`, `updated` | sayı | Zaman (ms) |

**Birleştirme kuralı:** Aynı kategoride, açık durumda ve yaklaşık 150 m içindeki yeni bildirim yeni kayıt açmaz. Var olan kaydın `count` değeri 1 artar, `notes` ve `medya` listelerine eklenir.

**Önceliklendirme önerisi (yönetici paneli için):** `puan = aciliyet ağırlığı (Kritik 100, Yüksek 60, Orta 30, Düşük 10) + 12 × log2(count)`. Afet Modu açıkken `life` olanlara +1000 eklenir. Böylece tek kişinin bildirdiği açık rögar, 20 kişinin bildirdiği çöpün üstünde kalır.

## "Gerçekten çözüldü mü?" onayı
Yönetici `status` değerini `Çözüldü` yapınca vatandaşa soru çıkar ("Bildirimlerim" ve haritadaki kart). Vatandaş isteğe bağlı olarak "sonra" fotoğrafı ekleyebilir.
- **Evet:** `dogrulandi = true`, `onay.evet` +1, `hist` listesine "Vatandaş onayladı" eklenir.
- **Hayır:** `status` tekrar `Alındı` olur, `itiraz` +1, `hist` listesine "Vatandaş itiraz etti: çözülmemiş" eklenir. Sorun belediye listesine geri düşer.

Yönetici panelinde önerilenler: `itiraz > 0` olan kayıtları "Yeniden açıldı" diye öne çıkarmak, `medya` içindeki önce/sonra fotoğraflarını yan yana göstermek.

## Afet Modu
`config/afet` belgesi: `{ "on": true }`. Bu belgeyi yönetici paneli açıp kapatır. Vatandaş ekranında kırmızı band ve hızlı bildirim butonları çıkar.

## Yönetici panelinin yapacakları
1. `reports` listesini önceliğe göre sırala ve haritada ünlem olarak göster (ünlem boyutu `count` ile büyür).
2. Birimi onayla: `unit` alanını güncelle, `status` = `Ekip yolda`, `hist` listesine ekle.
3. Çözüldü: `status` = `Çözüldü`. Vatandaş bunu "Bildirimlerim"de görür.
4. Afet Modu düğmesi: `config/afet`.

## Web sitesi + mobil uygulama olarak yayınlama
Aynı kod hem web sitesi hem mobil uygulama (PWA) olarak çalışır.
- Bilgisayarda: geniş ekran düzeni açılır, solda bildirim formu, sağda harita.
- Telefonda: alt menülü uygulama düzeni. "Uygulamayı yükle" butonuyla ana ekrana ikonla eklenir, tam ekran ve çevrimdışı açılır.

**Web sitesi olarak (ücretsiz, https):**
1. GitHub'da yeni bir depo aç ve bu klasördeki tüm dosyaları (icons klasörü dahil) yükle.
2. Settings > Pages > Branch: `main` / root > Save.
3. Bir iki dakika içinde `https://KULLANICIADI.github.io/DEPOADI/` adresinde yayında olur. Netlify ya da Vercel de olur.

**Telefona uygulama olarak:**
- Android (Chrome): siteyi aç, "Uygulamayı yükle" butonuna ya da menüdeki "Uygulamayı yükle / Ana ekrana ekle" seçeneğine bas.
- iPhone (Safari): Paylaş > Ana Ekrana Ekle.
- Mağaza paketi (APK) gerekirse: yayınlanan site adresini pwabuilder.com'a ver, Android paketi oluştursun.

**Yayınlanan sürümde dikkat:** Ortak veritabanı bağlanana kadar her cihaz kendi verisini görür (demo modu). Yapay zekâ yerine anahtar kelime sınıflandırıcısı, Claude dikte yerine tarayıcının Türkçe ses tanıması çalışır. GPS ve fotoğraf/video ekleme çalışır. Belediye paneliyle canlı bağlantı için ortak bir veritabanı (ör. Firebase) gerekir. `save()` ve veri dinleme kısmı o veritabanına bağlanacak.

## Notlar
- GPS, mikrofon ve dosya yükleme gerçek kullanımda https üzerinden yayınlanmış bir sayfada çalışır.
- Sistem 112'nin yerine geçmez. Hayati durumlarda uygulama kullanıcıyı 112'ye yönlendirir.
