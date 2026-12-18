# Komut satırı (ekran-cli)

Kayıtları betiklerden, zamanlanmış görevlerden ya da test otomasyonundan almak için.

## Nerede?

| Ortam | Yol |
|---|---|
| Kurulu paket | `%LOCALAPPDATA%\Programs\ekran\ekran-cli.exe` |
| Taşınabilir paket | Açılan klasördeki `ekran-cli.exe` |
| Geliştirme | `.\.venv\Scripts\ekran.exe` (tepsi uygulaması: `ekran-gui.exe`) |

Geliştirme ortamında aşağıdaki örneklerde `ekran-cli` yerine `ekran` yazın. Her komut için: `ekran-cli <komut> --help`. Sürüm: `--version`.

## Komutlar

| Komut | İş |
|---|---|
| `record` | Ekranı kaydet |
| `shot` | Ekran görüntüsü al (PNG) |
| `trim` | Videonun başını / sonunu kes |
| `gif` | Videodan GIF üret |
| `guide` | Tıklamalardan adım adım rehber üret |
| `speech-model` | Konuşma-yazı modelini indir |
| `share` | Videoyu paylaşım hedefine gönder |
| `doctor` | Ortamı denetle |

## record

```powershell
ekran-cli record --duration 60 --audio both --share
ekran-cli record --region 0,0,1280,720 -o demo.mp4
ekran-cli record --window "Visual Studio Code" -o d.mp4
```

| Seçenek | Anlamı |
|---|---|
| `--duration SN` | Kayıt süresi; verilmezse `Ctrl+C` ile durur |
| `-o DOSYA` | Çıktı; verilmezse ayarlardaki klasör ve ad kalıbı |
| `--fullscreen` | Birincil monitör (varsayılan) |
| `--monitor N` | N numaralı monitör (numaralar `doctor` çıktısında) |
| `--window BAŞLIK` | Pencere; başlığın bir parçası yeter, büyük/küçük harf önemsiz |
| `--region X,Y,G,Y` | Alan (x, y, genişlik, yükseklik) |
| `--audio none\|mic\|system\|both` | Varsayılan `system` |
| `--mic "AD"` | Mikrofonu adıyla seç |
| `--fps N` | Kare/sn (varsayılan yönteme göre 30 ya da 15) |
| `--backend auto\|ddagrab\|gdigrab` | Yakalama yöntemi |
| `--encoder auto\|h264_nvenc\|h264_qsv\|h264_amf\|libx264` | Kodlayıcı |
| `--share` | Kayıt bitince gönder |

## shot

`ekran-cli shot [-o dosya.png] [--monitor N | --region X,Y,G,Y | --all]`. Varsayılan birincil monitördür; `--all` bütün monitörleri tek görüntüde alır.

## trim

```powershell
ekran-cli trim demo.mp4 --start 2 --cut-end 3
ekran-cli trim demo.mp4 --start 0:05.5 --end 1:30
```

`--start`, `--end` ve `--cut-end` (sondan kesilecek süre) saniye (`2`) ya da dakika:saniye (`1:05.5`) alır. Varsayılan çıktı `<ad>_kirpik.mp4`.

## gif

`ekran-cli gif DOSYA [--fps 10] [--width 960] [-o çıktı.gif]`. Varsayılan çıktı videonun yanına `.gif`; küçük video büyütülmez.

## guide ve speech-model

```powershell
ekran-cli guide demo.mp4
ekran-cli speech-model && ekran-cli guide demo.mp4 --speech --language tr
```

- `guide DOSYA [-o klasör] [--speech] [--model base|small] [--language auto|tr|en]`: videonun yanında `<ad>.steps.json` bulunmalıdır. Düzenleme penceresi açmadan `<ad>_rehber` klasörünü yazar; `--speech` ile `altyazi.srt` da üretilir.
- `speech-model [base|small]`: modeli bir kez indirir.

## share

`ekran-cli share DOSYA [--url ADRES] [--token BELİRTEÇ]`. Hedef ayarlardan alınır ("Paylaşımı aç" işaretli olmasa da çalışır). `--url` verilirse o webhook'a gönderilir; boş `--token` belirteci kapatır. Ayrıntı: [[Yukleme-Hedefleri]].

## doctor

`ekran-cli doctor`: sürüm, FFmpeg, kayıt klasörü, monitörler, kullanılacak kodlayıcı ve mikrofonları listeler. Sorun olduğunda ilk bakılacak yerdir.
