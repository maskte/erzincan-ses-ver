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
| `mahalle`, `adres`, `adresNotu` | metin | Mahalle, en yakın sokak, vatandaşın yer tarifi |
| `medya` | liste | `{id, url, tur: "foto" or "video"}` |
| `notes` | liste | `{t, text}`: her vatandaşın anlattığı |
| `hist` | liste | `{s, t}`: durum geçmişi (`s` durum, `t` zaman) |
| `created`, `updated` | sayı | Zaman (ms) |

**Birleştirme kuralı:** Aynı kategoride, açık durumda ve yaklaşık 150 m içindeki yeni bildirim yeni kayıt açmaz. Var olan kaydın `count` değeri 1 artar, `notes` ve `medya` listelerine eklenir.

**Önceliklendirme önerisi (yönetici paneli için):** `puan = aciliyet ağırlığı (Kritik 100, Yüksek 60, Orta 30, Düşük 10) + 12 × log2(count)`. Afet Modu açıkken `life` olanlara +1000 eklenir. Böylece tek kişinin bildirdiği açık rögar, 20 kişinin bildirdiği çöpün üstünde kalır.

## Afet Modu
`config/afet` belgesi: `{ "on": true }`. Bu belgeyi yönetici paneli açıp kapatır. Vatandaş ekranında kırmızı band ve hızlı bildirim butonları çıkar.

## Yönetici panelinin yapacakları
1. `reports` listesini önceliğe göre sırala ve haritada ünlem olarak göster (ünlem boyutu `count` ile büyür).
2. Birimi onayla: `unit` alanını güncelle, `status` = `Ekip yolda`, `hist` listesine ekle.
3. Çözüldü: `status` = `Çözüldü`. Vatandaş bunu "Bildirimlerim"de görür.
4. Afet Modu düğmesi: `config/afet`.

## Notlar
- GPS, mikrofon ve dosya yükleme gerçek kullanımda https üzerinden yayınlanmış bir sayfada çalışır.
- Sistem 112'nin yerine geçmez. Hayati durumlarda uygulama kullanıcıyı 112'ye yönlendirir.
