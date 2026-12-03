# Derlify sürümleri

Bu depo **yalnızca kurulum paketlerini** tutar. Derlify (eski adıyla Derli Toplu) masaüstünüzü ve indirilenler klasörünüzü tek tıkla düzenler.
**Hiçbir dosya silinmez:** dosyalar yalnızca taşınır, her taşıma günlüğe yazılır ve «Geri Al» ile eski yerine döner.

Kaynak kod özel bir depodadır ve burada yayımlanmaz. Bu depoda uygulama kaynağı, kişisel veri ya da parola/anahtar yoktur.

## Windows

- En güncel sürüm: [Sürümler sayfası (Latest)](https://github.com/OzdKerem/derlify-releases/releases/latest) → kurulum zip’ini indirin.
- Zip’i açıp `Kur.cmd` dosyasına çift tıklayın. Yönetici izni gerekmez. Ayrıntılar paketin içindeki `BENIOKU.txt` dosyasında.
- Otomatik güncelleme bilgisi: [latest.json](https://github.com/OzdKerem/derlify-releases/releases/latest/download/latest.json)

## macOS (Apple Silicon ve Intel)

1. Mac’inize uygun dosyayı indirin:
   - Apple Silicon (M1/M2/M3/M4): [Derlify-1.2.0-mac-arm64.dmg](https://github.com/OzdKerem/derlify-releases/releases/download/mac-linux-v1.2.0/Derlify-1.2.0-mac-arm64.dmg) ya da [.zip](https://github.com/OzdKerem/derlify-releases/releases/download/mac-linux-v1.2.0/Derlify-1.2.0-mac-arm64.zip)
   - Intel: [Derlify-1.2.0-mac-x86_64.dmg](https://github.com/OzdKerem/derlify-releases/releases/download/mac-linux-v1.2.0/Derlify-1.2.0-mac-x86_64.dmg) ya da [.zip](https://github.com/OzdKerem/derlify-releases/releases/download/mac-linux-v1.2.0/Derlify-1.2.0-mac-x86_64.zip)
   - Hangisi? Sol üstteki  menüsü > «Bu Mac Hakkında»: «Çip: Apple M…» yazıyorsa Apple Silicon, «İşlemci: Intel» yazıyorsa Intel.
2. DMG’yi açıp **Derlify**’ı **Uygulamalar** (Applications) klasörüne sürükleyin.
3. **İlk açılış (Gatekeeper):** Uygulama Apple noter onaylı değildir, bu yüzden ilk açılışta macOS uyarı verir:
   - Derlify’a **sağ tıklayın** (ya da Control + tık) > **Aç** > açılan pencerede tekrar **Aç**.
   - macOS 15 Sequoia ve sonrası: Derlify’ı bir kez açmayı deneyin, sonra **Sistem Ayarları > Gizlilik ve Güvenlik**’e gidin, en altta «Derlify engellendi» yanındaki **Yine de Aç** düğmesine basın ve onaylayın.
   - Bu yalnızca bir kez yapılır.
4. Derlify Masaüstü / İndirilenler / Belgeler klasörlerine erişim izni ister; **İzin Ver** deyin.

## Linux (x86_64)

- **AppImage (önerilen):** [Derlify-1.2.0-x86_64.AppImage](https://github.com/OzdKerem/derlify-releases/releases/download/mac-linux-v1.2.0/Derlify-1.2.0-x86_64.AppImage)
  ```
  chmod +x Derlify-1.2.0-x86_64.AppImage
  ./Derlify-1.2.0-x86_64.AppImage
  ```
  Açılmazsa FUSE 2 kitaplığını kurun: `sudo apt install libfuse2` (Ubuntu 24.04’te `libfuse2t64`).
- **tar.gz:** [Derlify-1.2.0-linux-x86_64.tar.gz](https://github.com/OzdKerem/derlify-releases/releases/download/mac-linux-v1.2.0/Derlify-1.2.0-linux-x86_64.tar.gz)
  ```
  tar xzf Derlify-1.2.0-linux-x86_64.tar.gz
  cd Derlify-1.2.0 && ./kur.sh
  ```
  Uygulama menüsünde «Derlify» görünür (kaldırmak için `./kaldir.sh`; ayarlarınız ve günlükleriniz kalır).
- Ubuntu 22.04+, Debian 12+, Fedora 36+ ve benzerlerinde çalışır.

## Güncelleme

Derlify açılışta yeni sürüm olup olmadığına bakar; varsa indirir, **SHA-256** ile doğrular, eski sürümü yedekler ve yerinde değiştirir (sorun çıkarsa eski sürüme döner). Ayarlar > Güncelleme’den kapatılabilir.
macOS ve Linux akışları Windows’tan ayrıdır: [feed/latest-mac.json](feed/latest-mac.json), [feed/latest-linux.json](feed/latest-linux.json).

## Bütün sürümler

[Sürümler sayfası](https://github.com/OzdKerem/derlify-releases/releases) · Her sürümde dosyaların SHA-256 özetleri yazılıdır.
