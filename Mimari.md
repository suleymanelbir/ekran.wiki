# Mimari

## Teknoloji yığını

| Katman | Teknoloji |
|---|---|
| Dil / arayüz | Python 3.12, PySide6 (Qt 6) tepsi uygulaması |
| Görüntü | FFmpeg alt süreci; `ddagrab` (Desktop Duplication), olmazsa `gdigrab` |
| Kodlayıcı | `h264_nvenc` → `h264_qsv` → `h264_amf` → `libx264` (ilk çalışan) |
| Sistem sesi | WASAPI loopback (PyAudioWPatch) |
| Mikrofon | FFmpeg `dshow` girişi; seviye `astats` |
| Paylaşım | Webhook, S3 (bağımlılıksız AWS Signature V4), SFTP (Windows OpenSSH) |
| Konuşma-yazı | Yerel whisper.cpp |
| Paketleme | PyInstaller + Inno Setup (setup.exe, portable zip) |
| Test | 280+ pytest; Qt testleri ekransız (offscreen) |

## Klasör yapısı

```
src/ekran/
  recorder/   kayıt motoru (FFmpeg komutu, monitörler, ses)
  ui/         tepsi, seçiciler, kayıt çubuğu, kart, kırpma, bulanıklaştırma, ayarlar
  share/      webhook, S3, SFTP
  convert.py  GIF, kırpma, birleştirme, bulanıklaştırma
  cli.py      ekran-cli
  guide.py, steps.py, transcribe.py   adım adım rehber ve konuşma-yazı
  secret.py   DPAPI ile gizli bilgi saklama
installer/    PyInstaller ve Inno Setup dosyaları
extras/sunucu/ SFTP için sunucu tarafı betikler
docs/         kullanım kılavuzu ve tanıtım sayfası
tests/        pytest testleri
```

## Veri akışı

```mermaid
flowchart LR
  K[Kısayol / CLI] --> R[Kayıt motoru]
  R -->|ekran kartından kare| F[FFmpeg + kodlayıcı]
  A[WASAPI / dshow ses] --> F
  F --> V[(MP4 dosyası)]
  V --> E[Kırp / GIF / Gizle / Rehber]
  V --> S[Paylaşım]
  S --> W[Webhook]
  S --> M[MinIO / S3]
  S --> P[SFTP]
```

## Notlar

- Uygulama pencereleri kendi kaydına girmez (`SetWindowDisplayAffinity`).
- Duraklat/sürdür: her ara ayrı parça yazılır, durdurunca `concat` ile yeniden kodlamadan birleştirilir.
- FFmpeg ayrı bir süreç olarak çalışır ve GPL v3 lisanslıdır; Qt/PySide6 LGPL v3'tür. Üçüncü taraf lisanslar kurulum klasöründeki `licenses\` altındadır.
