# Sohbet

İki kişilik, uçtan uca şifreli basit sohbet penceresi. Tek dosya (`index.html`), sunucu gerektirmez.

## Nasıl çalışır
- Sayfa GitHub Pages'ten yayınlanır.
- Mesajlar ücretsiz [ntfy.sh](https://ntfy.sh) servisi üzerinden iletilir (hesap gerekmez).
- Her mesaj tarayıcıda **AES-GCM** ile oda şifresinden türetilen anahtarla şifrelenir; ntfy sadece anlamsız veri görür.
- Oda adı da şifreden türetilir: aynı şifreyi giren iki kişi aynı odaya düşer.

## Kullanım
1. Sayfayı aç, adını ve oda şifresini gir (en az 6 karakter, tahmin edilmesi zor bir şey seç).
2. Arkadaşına sayfa linkini ve şifreyi (başka bir kanaldan) ilet; o da aynı şifreyle girsin.

## Sınırlar
- ntfy.sh mesajları sunucuda ~12 saat tutar. Daha eski mesajlar sadece o cihazın tarayıcısında (localStorage) kalır; yani biri 12 saatten uzun çevrimdışı kalırsa arada gelenleri göremez.
- ntfy.sh ücretsiz kullanımda kişi (IP) başına günde ~250 mesaj sınırı var.
