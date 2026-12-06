# Ev TV — Media Station X Arayüzü

Philips 55PML9008 (Titan OS) üzerinde Media Station X ile çalışan GitHub Pages tabanlı özel TV arayüzü iskeleti.

## Hızlı Kurulum

1. `msx/start.json` ve `msx/menu.json` içindeki `KULLANICIADI` ifadelerini kendi GitHub kullanıcı adınızla değiştirin.
2. GitHub'da `tv-arayuz` adında **Public** bir repo açın ve bu klasördeki tüm dosyaları (`index.html`, `README.md`, `msx/`) yükleyin.
3. GitHub repo ayarlarından **Settings → Pages → Source: Deploy from a branch (`main` / `root`)** seçeneğini kaydedin.
4. TV'de **Media Station X → Settings → Start Parameter → Setup** ekranına şunu yazın:
   `KULLANICIADI.github.io/tv-arayuz`
