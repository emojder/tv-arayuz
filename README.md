# Ev TV — Media Station X Arayüzü (Vercel)

Philips TV (Titan OS) üzerindeki Media Station X uygulaması için klasörsüz (düz) yapıda, CORS destekli Vercel portalı.

## Dosya Yapısı (Tamamı Ana Dizinde)

- `vercel.json`: CORS izin başlıklarını (`Access-Control-Allow-Origin: *`) ekler ve `/msx/*` isteklerini otomatik olarak ana dizine yönlendirir. Bu sayede GitHub'da alt klasör oluşturmaya gerek kalmaz.
- `start.json`: Media Station X başlangıç dosyası (`menu.json` adresini gösterir).
- `menu.json`: Sol menü yapısı (`ana-ekran.json`, Yenile ve Ayarlar).
- `ana-ekran.json`: TV ana ekran kartları ve video oynatma şablonları.
- `index.html`: Tarayıcıdan bağlantı ve JSON kontrolü yapmak için durum sayfası.

## TV Kurulumu

1. Media Station X uygulamasını aç.
2. **Settings → Start Parameter → Setup** yolunu izle.
3. Ekrana yalnızca `tv-arayuz.vercel.app` yaz ve onayla.
4. Çıkan onay penceresinde **Yes** seçeneğine bas.
