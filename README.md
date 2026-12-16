# Kalori takip

Telefona kurulabilen, internetsiz de çalışan kalori ve makro takip uygulaması (PWA).

**Adres:** https://tunaozkardesler.github.io/kalori-takip/

- Yaklaşık 1200 genel besin. Kaynak: İsviçre Besin Değerleri Veritabanı (naehrwertdaten.ch, sürüm 7.1). Sık kullanılanların Türkçe adları da var.
- Öğün öğün gramla kayıt, kalan kalori ve protein, tariflerden öneriler.
- Kendi yemeğini malzemeleriyle kaydetme (porsiyon ya da pişmiş gram üzerinden).
- Ara sıra yapılan tartılar için kilo grafiği ve haftalık ortalamalar.

## Telefona kur

- **iPhone (Safari):** Adresi aç → Paylaş → **Ana Ekrana Ekle**.
- **Android (Chrome):** Adresi aç → menü (⋮) → **Uygulamayı yükle**.

## Kayıtlar nerede durur?

Kayıtlar önce telefonun kendi hafızasına yazılır. Bu repoda kimsenin verisi yoktur. Kayıtların yedeklenmesini ve cihazların arasında eşitlenmesini istiyorsan:

1. Kendi GitHub hesabında **özel (Private)** boş bir repo aç, örneğin `kalori-log`.
2. https://github.com/settings/personal-access-tokens/new adresinden bir **fine-grained token** oluştur:
   - Repository access: **Only select repositories** → az önce açtığın repo
   - Permissions → Repository permissions → **Contents: Read and write**. Başka hiçbir şey seçme.
3. Uygulamada **Geçmiş → Senkron (GitHub)** bölümüne kullanıcı adını, repo adını ve token'ı gir, sonra **Bağlan ve senkronla**'ya bas.

Kayıtlar repoda `log/YYYY-MM-DD.json` dosyalarına, hedefler ve kendi yemeklerin `ayarlar.json` dosyasına yazılır. Token sadece senin telefonunda durur; kimseyle paylaşma.

GitHub kullanmak istemezsen, aynı bölümdeki **Yedeği indir** butonuyla ara sıra yedek alabilirsin.

## Güncelleme

Bir dosya değiştiğinde `sw.js` içindeki `VERSION` değerini artır (örn. `kalori-v2`). Telefon bir sonraki açılışta yeni sürümü alır; kayıtlar silinmez.
