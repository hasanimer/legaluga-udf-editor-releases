# Legaluga UDF Editor

Windows, macOS ve Linux için Legaluga UDF Editor kurulum paketleri.

[İndirme ve kurulum](https://legaluga.com/udf-editor/indir)

Bu depo yalnızca dağıtım paketlerini, sürüm notlarını ve dağıtım bilgilerini içerir. Uygulama kaynak kodu burada yayımlanmaz.

Her sürümün dosya özetleri SHA256SUMS.txt dosyasında bulunur.

## İndirme sitesi

`site/` klasörü [legaluga.com/udf-editor/indir](https://legaluga.com/udf-editor/indir) sayfasını ve masaüstü uygulamasının sürüm kaynağı olan `https://legaluga.com/downloads/udf-editor/stable.json` dosyasını içerir. Vercel'deki `legaluga-desktop-downloads` projesi bu klasörü derlemeden yayınlar; `main` dalına gelen her değişiklik canlıya çıkar.

Yeni sürümde `scripts/prepare-desktop-publication.mjs` çıktısındaki `site/` klasörünün içeriğini buraya kopyalayın. `stable.json` değişince kurulu uygulamalar altı saat içinde güncelleme bildirimi gösterir; bu yüzden değişikliği GitHub sürümü yayımlandıktan sonra birleştirin.


## Gizli anahtar taraması (gitleaks)

Anahtar, token ya da parola yanlışlıkla commit'lenmesin diye depoda [gitleaks](https://github.com/gitleaks/gitleaks) için bir `pre-commit` kancası vardır. Her geliştirici bir kez etkinleştirir:

```bash
pip install pre-commit        # veya: brew install pre-commit
pre-commit install            # kancayı bu depoya kurar
pre-commit run gitleaks --all-files   # (isteğe bağlı) mevcut dosyaları tara
```

Kanca, commit'lenecek değişiklikte gizli değer bulursa commit'i durdurur. Bulduğunuz değeri koda ya da `.env` benzeri izlenen dosyalara yazmayın; gizli değerler ortam değişkeni ya da ilgili platformun secrets yöneticisinde tutulur.
