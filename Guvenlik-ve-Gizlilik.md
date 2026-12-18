# Güvenlik ve gizlilik

## Ağ trafiği

- Telemetri ve hesap yoktur.
- ekran ağa yalnız iki iş için çıkar:
  1. Paylaşımı açarsanız, sizin verdiğiniz adrese video göndermek için.
  2. Günde en fazla bir kez GitHub'a son sürümün numarasını sormak için (yalnız `ekran/<sürüm>` kimliğiyle). **Ayarlar → Genel → Başlangıç → Yeni sürüm çıkınca haber ver** ile kapatılır.

## Gizli bilgiler

- Webhook belirteci ve S3 gizli anahtarı yerel `ayarlar.json` içinde **Windows DPAPI** ile şifreli saklanır; Windows kullanıcı hesabına bağlıdır.
- SFTP parolası hiç sorulmaz ve saklanmaz (yalnız anahtarla giriş).

## Kayıt içeriği

- **Tuş gösterimi:** "Yalnız kısayollar" kipinde düz yazılan harfler gösterilmez; parolalar videoya girmez. "Tüm tuşlar" kipinde her şey görünür.
- **Rehber:** yalnız tıklamalar, kısayollar, tıklanan öğenin görünen adı ve pencere başlığı kaydedilir; yazılan metin ve metin kutusu içeriği kaydedilmez.
- **Konuşma-yazı:** yerel whisper.cpp ile yapılır; ses bilgisayardan çıkmaz.
- Kayıt çubuğu, alan çerçevesi, geri sayım ve çizim araç çubuğu videoya girmez; kamera, tuş/tıklama gösterimi ve çizimler bilerek girer.
- **Gizleme** kayıttan sonra yapılır; orijinal video ayrı dosya olarak kalır. Kesin gizlilik için "Siyah kutu" seçin ve orijinali silin.

## Dosya konumları

Ayarlar `%APPDATA%\ekran\ayarlar.json` (portable: `veri\`), günlük `ekran.log`, kayıtlar varsayılan olarak `Videolar\ekran`.

## İmzalama

Sürümler henüz kod imzalı değildir; indirmeyi yalnız Releases sayfasından yapın ve SHA-256 özetini doğrulayın. Güvenlik bildirimi için depodaki `SECURITY.md` dosyasına bakın.
