# Sık sorulan sorular

**Windows "kişisel bilgisayarınızı korudu" uyarısı veriyor, güvenli mi?**
Program henüz kod imzalı değil ve yeni olduğu için tanınmıyor. Kaynak kodu açıktır; yalnız Releases sayfasından indirin, SHA-256'yı doğrulayın, sonra **Ek bilgi → Yine de çalıştır** deyin.

**Linux ya da macOS sürümü var mı?**
Hayır; yalnız Windows 10/11 (64 bit). Linux README'de "katkıya açık" olarak listelenmiştir.

**"Tam ekran" neden yalnız bir monitörü kaydediyor?**
Tam ekran birincil monitördür. Diğerleri için alan kaydı ya da `ekran-cli record --monitor N` kullanın.

**Pencere kaydı pencereyi izliyor mu?**
Hayır; pencere taşınırsa kaydedilen alan yerinde kalır.

**Videom paylaşıldı mı, nereye gidiyor?**
Paylaşım varsayılan kapalıdır. Yalnız Paylaşım sekmesinde kendi verdiğiniz webhook, S3 ya da SFTP adresine gider.

**Bulanıklaştırma orijinal videoyu değiştirir mi?**
Hayır, `<ad>_gizli.mp4` yeni dosya olarak yazılır; orijinal kalır. Paylaşmadan önce orijinali silmeyi unutmayın.

**Sorun olduğunda nereye bakmalıyım?**
Önce `ekran-cli doctor`, sonra `%APPDATA%\ekran\ekran.log` günlüğü.

**Uygulama kendini güncelliyor mu?**
Hayır; yeni sürüm çıkınca bildirir, kurulumu sizin yapmanız gerekir.
