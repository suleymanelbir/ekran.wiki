# Kurulum

## Gereksinimler

- Windows 10 veya 11, 64 bit.
- Kurulum yönetici izni istemez.
- Eski ekran kartlarında ekran kartıyla yakalama çalışmaz; yedek yöntemle kayıt en fazla yaklaşık 15 kare/sn olur.

## Kurulumlu sürüm

1. [ekran-setup.exe](https://github.com/suleymanelbir/ekran/releases/latest/download/ekran-setup.exe) dosyasını indirin (her zaman en son sürüm).
2. Çalıştırın. Program `%LOCALAPPDATA%\Programs\ekran` klasörüne kurulur.
3. Simge saatin yanındaki tepside belirir.

## Taşınabilir sürüm

[ekran-portable.zip](https://github.com/suleymanelbir/ekran/releases/latest/download/ekran-portable.zip) dosyasını bir klasöre açın ve `ekran.exe`'yi çalıştırın. Ayarlar açıldığı klasördeki `veri\` altına yazılır.

## SmartScreen uyarısı

Program henüz kod imzalama sertifikasıyla imzalı değildir; Windows "kişisel bilgisayarınızı korudu" uyarısı gösterebilir. **Ek bilgi** ardından **Yine de çalıştır**'a tıklayın. README'ye göre kod imzalama için SignPath Foundation'a başvuru aşamasındadır.

Dosyayı yalnız deponun Releases sayfasından indirin ve SHA-256 özetini doğrulayın:

```powershell
Get-FileHash .\ekran-*-setup.exe -Algorithm SHA256
```

## Güncelleme ve kaldırma

- Uygulama kendini güncellemez; yeni sürümü indirip kurmanız gerekir. Yeni sürüm çıkınca bildirim gösterebilir (Ayarlar'dan kapatılır).
- Kaldırmak için Ayarlar → Uygulamalar → ekran → Kaldır. Ayarlar (`%APPDATA%\ekran`) silinmez.

## Kaynaktan çalıştırma (geliştirme)

Gerekenler: Python 3.12 ve FFmpeg (PATH'te ya da `EKRAN_FFMPEG` ortam değişkeniyle).

```powershell
winget install --id Python.Python.3.12 -e --scope user
winget install --id Gyan.FFmpeg -e
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -e ".[dev]"
.\.venv\Scripts\python.exe -m pytest
```

Kurulum paketini üretmek için depodaki `installer/README.md` dosyasına bakın (PyInstaller kullanılır).
