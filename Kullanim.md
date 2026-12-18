# Kullanım

## İlk kayıt

1. ekran'ı başlatın; simge tepside görünür.
2. `Ctrl+Shift+R` ile kaydı başlatın, aynı kısayolla durdurun.
3. Sağ altta çıkan **kayıt kartından** kırpabilir, GIF yapabilir, bulanıklaştırabilir, adlandırabilir ya da gönderebilirsiniz.

## Kısayollar (Ayarlar → Genel → Kısayollar'dan değişir)

| Kısayol | İş |
|---|---|
| `Ctrl+Shift+R` | Tam ekran kaydı başlat / durdur |
| `Ctrl+Shift+A` | Alan seçip kaydet |
| `Ctrl+Shift+E` | Pencere seçip kaydet |
| `Ctrl+Shift+4` | Alan seçip ekran görüntüsü al |
| `Ctrl+Shift+F9` | Duraklat / sürdür |
| `Ctrl+Shift+F8` | Kayıtta ekrana çiz (çizim kipinde `P` kalem, `A` ok, `B` kutu) |

## Kayıt sırasında

- **Ses:** sistem sesi, mikrofon, ikisi ya da sessiz. Kulaklık takılınca sistem sesi yeni aygıta geçer.
- **Kamera:** köşede yuvarlak kamera görüntüsü (küçük/orta/büyük).
- **Göster:** basılan kısayollar ve fare tıklamaları videoya işlenebilir.
- **Geri sayım:** yok, 3, 5 ya da 10 saniye.

## Kayıttan sonra

| İşlem | Not |
|---|---|
| Kırp | Kare doğruluğunda; video yeniden kodlanır. Çıktı `<ad>_kirpik.mp4` |
| GIF yap | Kare hızı 5-20, genişlik 480-1280 px. Çıktı `<ad>.gif` |
| Bulanıklaştır | Bulanık, pikselli ya da siyah kutu; kutular boyutlandırılabilir, istenirse yalnız belli saniyelerde. Çıktı `<ad>_gizli.mp4` |
| Yeniden adlandır | `F2`; dosya adı kalıbı `{tarih}`, `{saat}`, `{yil}`, `{ay}`, `{gun}` kullanır |
| Gönder | Paylaşım açıksa; bkz. [[Yukleme-Hedefleri]] |

Aynı adda dosya varsa `_2`, `_3` eklenir; hiçbir dosyanın üstüne yazılmaz.

## Adım adım rehber

Ayarlardan **Rehber için adımları kaydet** açıkken kayıt yapılırsa tıklamalar ve kısayollar videonun yanına `<ad>.steps.json` olarak yazılır. Karttaki **Rehber** düğmesi adımları düzenleme ekranında açar (sil, sırala, açıkla) ve `<ad>_rehber` klasörüne HTML + Markdown rehber üretir. İsteğe bağlı olarak konuşmanız yerel whisper.cpp ile yazıya dökülür (model bir kez indirilir: temel 148 MB, küçük 488 MB).

## Ayarlar özeti

- **Kalite:** düşük / orta / yüksek; kare hızı otomatik, 15, 30 ya da 60.
- **Kayıt klasörü:** varsayılan `Videolar\ekran`.
- **Windows açılınca başlat** ve **yeni sürüm bildirimi** seçenekleri.

Komut satırı için [[Komut-Satiri]] sayfasına bakın.
