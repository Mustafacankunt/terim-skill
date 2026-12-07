# #terim

Claude için bir skill. Açıkken Claude, cevaplarında geçen teknik ya da az bilinen terimleri terimin hemen yanında, kısa ve günlük bir dille açıklar. Böylece okurken durup başka bir yerde aramana gerek kalmaz.

> Kapalı bir sistemde entropi *(düzensizlik ölçüsü; bir şeyin ne kadar "dağınık" olduğu)* zamanla artar.

Kısa açıklamalar parantez içinde, uzunlar cevabın sonunda dipnot olarak gelir. Kod bloklarına, formüllerin içine, üretilen belgelere ve e-posta taslaklarına dokunmaz.

## Komutlar

| Komut | Ne yapar |
|---|---|
| `#terim aç` / `#terim kapat` | Modu açar ya da kapatır (her sohbet kapalı başlar) |
| `#terim az` / `normal` / `çok` | Ne kadar çok terimin açıklanacağını ayarlar |
| `#terim çok fizik` | Ayarı sadece bir alan için değiştirir |
| `#terim "X"` | X'i 1-2 cümleyle açıklar |
| `#terim derin "X"` | X'i 3-4 cümle ve bir örnekle açıklar |
| `#terim biliyorum "X"` / `#terim unut "X"` | X'i kalıcı "biliyorum" listesine ekler ya da listeden çıkarır |
| `#terim liste` | Kalıcı listeyi gösterir |
| `#terim özet` | Bu sohbette açıklanan terimleri listeler |
| `#terim belge` | Son üretilen belgeye terim sözlüğü ekler |
| `#terim durum` | Modun durumunu ve ayarlarını gösterir |

Türkçe karakter olmadan da yazabilirsin: `#terim ac`, `#terim cok`, `#terim ozet`. Ayrıntılı kurallar [`terim/SKILL.md`](terim/SKILL.md) dosyasında.

## Kurulum

### claude.ai (web, masaüstü, mobil)

1. **Settings → Capabilities** bölümünde kod çalıştırma ve dosya oluşturma özelliğinin açık olduğundan emin ol.
2. `terim` klasörünü zip olarak sıkıştır. İçeriği değil klasörün kendisini sıkıştır: zip'in en üstünde `terim/SKILL.md` olmalı.
3. **Customize → Skills** bölümünden zip'i yükle ve açık konuma getir.

claude.ai'da açtığın skill'ler, aynı hesapla giriş yaptığın Claude Code oturumlarına da otomatik olarak gelir.

### Claude Code (sadece yerelde)

```bash
git clone https://github.com/Mustafacankunt/terim-skill.git
mkdir -p ~/.claude/skills
cp -r terim-skill/terim ~/.claude/skills/
```

Claude Code'da `/skills` yazarak skill'in yüklendiğini kontrol edebilirsin.

## Kalıcı "biliyorum" listesi

`#terim biliyorum` ile eklediğin terimler, Claude hesabındaki **"#terim biliyorum listesi"** adlı bir Docs belgesinde saklanır. Belge yoksa ilk eklemede Claude onu oluşturur. Bu listedeki terimler bir daha hiç açıklanmaz. Belgeyi elle de düzenleyebilirsin.

Docs desteği olmayan bir ortamda liste sadece o sohbet boyunca hatırlanır.
