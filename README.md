# Çin Daması — İki Kişilik Online

Telefondan ya da bilgisayardan iki kişinin online oynayabildiği Çin Daması (Chinese Checkers).
Kurulum gerektirmez, tek bir `index.html` dosyasıdır ve GitHub Pages'te çalışır.

## Nasıl oynanır
1. Bir kişi **Oda kur**'a basar ve çıkan linki arkadaşına gönderir.
2. Arkadaşı linke tıklar (ya da 5 harfli kodu girer) ve oyun başlar.
3. Taşına dokun, sonra gitmek istediğin kareye dokun (gidilebilecek yerler gösterilmez).

8x8 dama tahtasında, her oyuncunun 9 taşı karşılıklı köşelerde 3x3 kare halinde. Taşlar sadece ileri ya da sağa adım atar ya da
yanındaki taşın üzerinden (yine ileri ya da sağa) zincirleme atlar.

Kuralların tamamı oyunun içindeki **Kurallar** düğmesinde.

## Teknik
- Bağlantı WebRTC ile doğrudan iki tarayıcı arasında kurulur ([PeerJS](https://peerjs.com)). Sunucu yok.
- Odayı kuran taraf oyunun asıl kaydını tutar. Sayfası yenilenirse oyun kaldığı yerden devam eder.
- Bağlantı koparsa katılan taraf her 3 saniyede bir otomatik olarak yeniden bağlanmayı dener.
