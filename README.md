# Sohbet

İki kişilik, uçtan uca şifreli basit sohbet penceresi. Tek dosya (`index.html`), sunucu gerektirmez.

## Nasıl çalışır
- Sayfa GitHub Pages'ten yayınlanır.
- Mesajlar ücretsiz [ntfy.sh](https://ntfy.sh) servisi üzerinden iletilir (hesap gerekmez).
- Her mesaj tarayıcıda **AES-GCM** ile oda şifresinden türetilen anahtarla şifrelenir; ntfy sadece anlamsız veri görür.
- Oda adı da şifreden türetilir: aynı şifreyi giren iki kişi aynı odaya düşer.

## Özellikler
- 🎙️ **Sesli arama** (📞) ve 📹 **görüntülü arama**: WebRTC ile iki cihaz arasında doğrudan ve şifreli. Mikrofon kapatma, kamera kapatma/çevirme.
- 👂 **Ahize / 🔊 hoparlör** geçişi (tarayıcı izin veriyorsa; Android Chrome'da mikrofon girişi değiştirilerek yapılır, iPhone'da Safari'nin audioSession ayarıyla yapılır).
- 🎤 **Sesli mesaj** (en fazla 2 dakika)
- ✏️ **Düzenle**, 🗑️ **herkesten sil**, 📋 kopyala
- ✍️ **Yazıyor…** göstergesi
- 🟢 **Çevrimiçi / son görülme** (⋮ menüsünden gizlenebilir)
- 📎 **Video ve dosya** gönderme (en fazla 14 MB), 📍 **konum** ve 🟢 **canlı konum** (15 dk / 1 saat, uygulama açıkken)
- 📌 **Mesaj sabitleme**, ↩️ **kaydırarak yanıtla**, 🖼️ **medya galerisi**
- 🎨 **10 tema** (+ otomatik)
- 📱 **Ana ekrana ekle** (uygulama gibi açılır) ve 💾 **yedekle / geri yükle** (şifreli `.sohbet` dosyası)
- 🔍 **Mesajlarda arama** ve 👋 **dürtme** (⋮ menüsü)
- 🖼️ **Fotoğraf gönderme:** küçültülür, şifrelenir, ntfy'ye ek dosya olarak yüklenir.
- 😂 **Emoji tepkileri** ve ↩ **yanıtla:** mesaja dokun.
- ✓✓ **Görüldü bilgisi**
- 🔔 Sekme arka plandayken ses ve bildirim

## Kullanım
1. Sayfayı aç, adını ve oda şifresini gir (en az 6 karakter, tahmin edilmesi zor bir şey seç).
2. Arkadaşına sayfa linkini ve şifreyi (başka bir kanaldan) ilet; o da aynı şifreyle girsin.

## Telefon bildirimleri
Uygulama kapalıyken bildirim almak için ⋮ → 🔔 Telefon bildirimleri. Telefona ücretsiz **ntfy** uygulaması kurulur ve
ekranda gösterilen kişiye özel kanala abone olunur. Mesaj gelince o kanala içeriksiz bir bildirim ("Melih: yeni mesaj") gider.
Her mesaj için bildirim gider; karşı taraf o anda sohbeti okuyorsa gönderilmez.

## Gizlilik
- Site arama motorlarına kapalı (`noindex`, `robots.txt`).
- Oda şifresi menüden değiştirilebilir (🔑). Yeni şifreler "v2" olarak korunur: oda adı, şifreleme anahtarı ve kilit kodu ayrı ayrı 600 bin tur PBKDF2 ile türetilir, bu da deneme-yanılmayı çok yavaşlatır.
- `index.html` içindeki `LOCKS` doluysa site sadece o koda uyan oda şifresiyle açılır. Kod, menüdeki "🔒 Kilit kodu" ile üretilir; şifrenin kendisi değil, ondan türetilmiş tek yönlü bir özettir.

- 🙂 **Face ID kilidi** (⋮ menüsü): açıkken uygulama açılışta ve 30 saniyeden uzun arka planda kalınca Face ID ister. Yedek olarak oda şifresiyle açılır.

## Sınırlar
- ntfy.sh mesajları sunucuda ~12 saat tutar. Daha eski mesajlar sadece o cihazın tarayıcısında (localStorage) kalır; yani biri 12 saatten uzun çevrimdışı kalırsa arada gelenleri göremez.
- Fotoğraflar ntfy'de ~3 saat durur; o sürede açılmazsa karşı taraf göremez (gören cihazda kalıcı saklanır).
- Sesli arama için iki tarafın da sayfası açık olmalı. Bazı mobil operatör ağlarında doğrudan bağlantı kurulamayabilir (TURN sunucusu yok); öyle olursa Wi-Fi ile deneyin.
- ntfy.sh ücretsiz kullanımda kişi (IP) başına günde ~250 mesaj sınırı var.
