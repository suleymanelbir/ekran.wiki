# Yükleme hedefleri (paylaşım)

Paylaşım **varsayılan olarak kapalıdır**; açmadıkça hiçbir şey gönderilmez.

## Kurulum

1. Tepside **Ayarlar… → Paylaşım**.
2. **Paylaşımı aç** kutusunu işaretleyin.
3. **Hedef** seçin: *Webhook (n8n)*, *MinIO / S3* ya da *SFTP (scp)*.
4. Alanları doldurun.
5. İsterseniz **Kayıt bitince sormadan gönder** kutusunu işaretleyin.
6. **Bağlantıyı dene** ile sınayın (dosya yazmaz), sonra **Kaydet**.

Otomatik gönderim kapalıyken kayıt kartında **Gönder** düğmesi çıkar; sunucu bağlantı döndürürse düğme **Bağlantı** olur ve tıklamak bağlantıyı panoya kopyalar.

## Webhook (n8n)

| Alan | Açıklama | `ayarlar.json` |
|---|---|---|
| Adres | ör. `https://n8n.ornek.com/webhook/ekran` | `webhook_url` |
| Belirteç | İsteğe bağlı; `Authorization` başlığı olur (tek kelimeyse `Bearer` eklenir) | `webhook_token` |

Video `multipart/form-data` ile POST edilir:

| Alan | İçerik |
|---|---|
| `data` | Video dosyası |
| `event` | `recording` |
| `filename`, `size`, `duration`, `created_at`, `app` | Dosya adı, bayt, saniye, ISO 8601 zaman, `ekran <sürüm>` |

Sunucu `{"url": "https://..."}` (ya da `link` / `shareUrl`) döndürürse bağlantı kopyalanabilir. n8n'de: Webhook düğümü (POST, "Respond: Using 'Respond to Webhook' Node") → yükleme düğümü (S3, Drive, Nextcloud...) → Respond to Webhook. Kalıcı kullanımda akışı etkinleştirip `/webhook/` adresini kullanın (`/webhook-test/` yalnız test dinlerken çalışır).

## MinIO / S3

| Alan | Açıklama | `ayarlar.json` |
|---|---|---|
| Uç nokta | ör. `https://minio.ornek.com` | `s3_endpoint` |
| Kova | Bucket adı | `s3_bucket` |
| Erişim anahtarı | Access key | `s3_access_key` |
| Gizli anahtar | Secret key (şifreli saklanır) | `s3_secret_key` |
| Bölge | Varsayılan `us-east-1` | `s3_region` |
| Klasör öneki | İsteğe bağlı, ör. `ekran/` | `s3_prefix` |
| Genel adres | Girilirse bağlantı `<genel adres>/<dosya>`; girilmezse 7 gün geçerli imzalı bağlantı | `s3_public_url` |

Path-style adresleme ve AWS Signature V4 kullanılır; AWS S3, Cloudflare R2, Backblaze B2 gibi uyumlu servislerle çalışır. Sınır: 5 GB'tan büyük dosya gönderilemez (çok parçalı yükleme yok).

## SFTP

| Alan | Açıklama | `ayarlar.json` |
|---|---|---|
| Sunucu | ör. `sunucu.ornek.com` | `sftp_host` |
| Port | Varsayılan 22 | `sftp_port` |
| Kullanıcı | Sunucudaki kullanıcı | `sftp_user` |
| Uzak klasör | İsteğe bağlı | `sftp_dir` |
| Özel anahtar | İsteğe bağlı anahtar dosyası; boşsa ssh-agent ve `~/.ssh` denenir | `sftp_key` |
| Genel adres | İsteğe bağlı bağlantı adresi | `sftp_public_url` |

- Windows'un OpenSSH istemcisi (`scp.exe`) kullanılır.
- Yalnız anahtarla giriş: parola sorulmaz ve saklanmaz.
- Sunucu anahtarı ilk bağlantıda `known_hosts`'a kaydedilir.
- Gönderimde ilerleme yüzdesi gösterilmez.

## Sunucu tarafı yardımcı betikler

SFTP ile Linux sunucuya gönderiyorsanız depodaki `extras/sunucu` klasöründe iki betik vardır (yalnız `bash`, `curl`, `jq`, cron gerekir):

| Betik | İş |
|---|---|
| `ekran-telegram.sh` | Klasöre düşen yeni `.mp4/.gif/.png` dosyasını dakikada bir Telegram'a gönderir; 50 MB üstünde dosya yerine yolunu yazar |
| `ekran-temizlik.sh` | 30 günden eski dosyaları siler (`EKRAN_KEEP_DAYS`); `--dene` yalnız listeler |

## Gizli bilgilerin saklanması

Webhook belirteci ve S3 gizli anahtarı `ayarlar.json` içinde Windows DPAPI ile şifreli durur; başka hesap ya da bilgisayarda çözülemez. Ayrıntı: [[Guvenlik-ve-Gizlilik]].
