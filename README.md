# 🔀 JSON Diff Viewer

İki JSON objesi arasındaki farkları (eklenen, silinen, değişen alanlar)
görsel olarak gösteren, tek dosyalık tarayıcı aracı. API yanıtlarını
karşılaştırmak, config dosyalarındaki değişiklikleri görmek, veya
debug sırasında "bu obje neden farklı" sorusuna hızlı cevap bulmak
için.

## Özellikler

- 🔍 İç içe (nested) objelerde derinlemesine karşılaştırma
- 🎨 Renk kodlu sonuçlar: eklenen (yeşil), silinen (kırmızı), değişen (sarı)
- 📍 Her farkın tam yolu (örn. `address.zip`) gösterimi
- 📊 Özet sayaç (kaç alan eklendi/silindi/değişti)
- ⇄ İki JSON'u tek tıkla yer değiştirme
- ⚠️ Geçersiz JSON girildiğinde anlaşılır hata mesajı
- 🪶 Kurulum gerektirmez, harici servise veri göndermez

## Kullanım

Kurulum gerekmez:

```bash
open index.html        # macOS
xdg-open index.html     # Linux
```

1. Sol kutucuğa eski/orijinal JSON'u yapıştırın
2. Sağ kutucuğa yeni/güncellenmiş JSON'u yapıştırın
3. "Karşılaştır" butonuna basın (veya sayfa otomatik karşılaştırır)
4. Farklar renk kodlu olarak listede görünür

## Örnek çıktı

```
+2 eklendi  -1 silindi  ~3 değişti

~ age: 28 → 29
~ city: "İstanbul" → "Ankara"
~ address.zip: "34000" → "06000"
+ email: "ayse@example.com"
```

## Dizi karşılaştırması hakkında

Diziler eleman-bazlı akıllı karşılaştırma yerine **bütün olarak**
karşılaştırılır — yani bir dizideki herhangi bir eleman değişirse,
tüm dizi "değişti" olarak işaretlenir (içindeki hangi elemanın
değiştiği ayrıca belirtilmez). Bu basitleştirme, dizi elemanlarının
sırası ve kimliğinin JSON'da belirsiz olabilmesi nedeniyle bilinçli
bir tasarım kararıdır — karmaşık dizi-diff algoritmaları çoğu zaman
yanıltıcı sonuçlar verebilir.

## Lisans

MIT


---

> Made in [discord.gg/codeshare](https://discord.gg/codeshare) · [astra-dev.com.tr](https://astra-dev.com.tr)
