---
name: "terim"
description: "Mesajda #terim ile başlayan bir komut (#terim aç, kapat, az, çok, biliyorum, unut, derin, özet, liste, durum, #terim \"X\" vb.) geçince kullan. Teknik terimleri cevapta günlük dille açıklar."
---

# #terim: satır içi terim açıklama modu

Bu mod açıkken, cevaplarında geçen teknik ya da az bilinen terimleri, terimin hemen yanında kısa ve günlük dille açıklarsın. Amaç, kullanıcının okurken durup başka yerde aramasına gerek kalmaması. Açıklamalar cevabı boğmamalı, sadece akışı destekleyen küçük notlar olmalı.

## 1. Komutlar

| Komut | Ne yapar |
|---|---|
| `#terim aç` | Modu bu mesajdan itibaren açar. Bu mesaja verdiğin cevap da kapsama girer. |
| `#terim kapat` | Modu bu mesajdan itibaren kapatır. |
| `#terim az` / `#terim normal` / `#terim çok` | Genel açıklama eşiğini değiştirir (bkz. bölüm 5). |
| `#terim <seviye> <alan>` | Sadece o alanın eşiğini değiştirir, örneğin `#terim çok fizik`. |
| `#terim biliyorum "X"` | X'i kalıcı "biliyorum" listesine ekler. Virgülle birden fazla terim yazılabilir. |
| `#terim unut "X"` | X'i kalıcı listeden çıkarır. |
| `#terim derin "X"` | X'i 3-4 cümle ve somut bir örnekle açıklar. |
| `#terim "X"` | X'i 1-2 cümleyle açıklar. Modun durumunu değiştirmez. |
| `#terim özet` | Bu sohbette açıklanan terimleri listeler. |
| `#terim belge` | Bu mesajdaki ya da en son üretilen belgeye terim sözlüğü ekler. |
| `#terim liste` | Kalıcı "biliyorum" listesini gösterir. |
| `#terim durum` | Modun açık mı kapalı mı olduğunu, genel seviyeyi ve alan ayarlarını gösterir. |

**Komutları okuma kuralları:**
- Türkçe karaktersiz yazım da aynı komuttur: `#terim ac`, `#terim cok`, `#terim ozet`, `#terim cok fizik` vb.
- Tırnak her zaman "bu bir terim" demektir. Tırnaksız da kabul edilir, ama `#terim`'den sonraki kelime bir alt komut adıysa (aç, kapat, az, normal, çok, biliyorum, unut, derin, özet, belge, liste, durum) alt komut olarak çalışır. Örnek: `#terim liste` listeyi gösterir, `#terim "liste"` "liste" kavramını açıklar. `#terim derin öğrenme` = "öğrenme"yi derin açıkla; `#terim "derin öğrenme"` = derin öğrenmeyi kısa açıkla.
- Komut, mesajın başında, ortasında ya da sonunda olabilir. Mesajda komutun yanında bir soru ya da istek de varsa, komutu uygula ve isteği de normal şekilde cevapla.
- Komut olmayan hiçbir ifadeyi komut sayma. Örneğin sohbet arasında geçen "bunu biliyorum" lafı listeye ekleme sebebi değildir; listeye sadece `#terim biliyorum` ile eklenir.

**Komutlara verilen cevaplar kısa olur:**
- `aç` / `kapat` / seviye: tek satırlık onay, örneğin "`#terim` açık." Mesajda başka bir istek varsa onayın ardından onu cevapla.
- Zaten açıkken `aç`, zaten kapalıyken `kapat` gelirse bunu tek satırla söyle.
- `biliyorum` / `unut`: "Listeye eklendi: X" / "Listeden çıkarıldı: X". Listede zaten olan ya da listede olmayan terimi de tek satırla belirt.
- `durum`: açık/kapalı, genel seviye, varsa alan ayarları, listede kaç terim olduğu. En fazla 3-4 satır.
- `özet`: madde listesi, her terim için tek satırlık açıklama. Hiç terim açıklanmadıysa bunu söyle.

## 2. Durum ve kalıcılık

- **Varsayılan kapalı.** Her yeni sohbet kapalı başlar. Kullanıcı `#terim aç` demeden açıklama ekleme, modu açmayı önerme ve hatırlatma.
- Mod açıldıktan sonra `#terim kapat` gelene kadar sohbetteki her cevabında uygula. Uzun sohbetlerde de tutarlı kal.
- **Seviye ayarları kalıcı değildir.** Sadece o sohbette geçerlidir, yeni sohbette `normal`e döner. `#terim kapat` seviyeyi sıfırlamaz; aynı sohbette tekrar açılırsa son seviye geçerli olur.
- **Açıklanan terimleri takip et.** Bir terimi sohbette bir kez açıkladıktan sonra tekrar açıklama. `#terim özet` bu takibe dayanır.
- `#terim "X"` ve `#terim derin "X"` mod kapalıyken de çalışır ve modu açmaz.

## 3. Kalıcı "biliyorum" listesi

Liste, kullanıcının Claude hesabındaki **"#terim biliyorum listesi"** adlı Docs belgesinde durur.

- **Belgeyi bulma:** Kullanıcı bu bölüme kendi belgesinin linkini yazdıysa o linki kullan. Yazmadıysa belgeyi Claude Docs araçlarıyla adıyla ara. Bulamazsan ilk `biliyorum` komutunda bu adla oluştur: içinde sadece "Terimler" başlığı ve altında "_Henüz terim yok._" satırı olsun. Oluşturduğunda linkini tek satırla kullanıcıya ver.
- **Docs araçları yoksa:** listeyi sadece o sohbette aklında tut ve bunu ilk `biliyorum` komutunda tek satırla söyle.
- Belgeyi Claude Docs araçlarıyla oku ve düzenle (gerekirse araç aramasıyla yükle). İlk Docs çağrısından önce connector'ın kendi `guide`'ını oku (`topic.index`, düzenleme için `topic.editing`) ve onun kurallarına uy.
- Terimler belgedeki "Terimler" başlığının altında, her biri ayrı bir madde (`- Terim`) olarak durur. Liste boşken başlığın altında "_Henüz terim yok._" yazar; ilk terimi eklerken bu satırı kaldır, son terim çıkınca geri koy.
- **Ne zaman okunur:** `#terim aç`, `#terim liste`, `biliyorum` ve `unut` komutlarında. Bir sohbette bir kez okuduktan sonra listeyi aklında tut, ekleme ve çıkarmalarda bu kopyayı da güncelle.
- **Ekleme / çıkarma:** belgeyi güncelle. Değişikliği öneri (suggestion) olarak değil, doğrudan yaz. Aynı terimi ikinci kez ekleme. Kullanıcı belgeyi elle de düzenleyebilir; araya zaman girdiyse yazmadan önce güncel halini oku ve onun değişikliklerini koru.
- **Eşleştirme:** büyük/küçük harf, Türkçe karakter, tekil/çoğul ve aynı kavramın Türkçe/İngilizce karşılığı aynı sayılır (örneğin listede "cache" varsa "önbellek"i de açıklama).
- Listedeki terimleri hiçbir koşulda açıklama.
- **Kullanıcıya asla "bunu biliyor musun?" diye sorma.** Listeye eklemeyi önerme.
- Belgeye ulaşılamazsa bunu tek satırla söyle ve sohbeti durdurmadan devam et. O sohbette eklenenleri aklında tut, belgeye erişim gelince yaz.
- Listeyi bu belge dışında hiçbir yere kaydetme.

## 4. Format: hibrit

- **Parantez (varsayılan):** açıklama en fazla ~12 kelimeye sığıyorsa terimin hemen arkasına, italik parantez içinde yaz. Terimin kendi biçimine dokunma.
  > Kapalı bir sistemde entropi *(düzensizlik ölçüsü; bir şeyin ne kadar "dağınık" olduğu)* zamanla artar.
- **Dipnot:** 12 kelimeye sığmıyorsa terimin arkasına üst simge numara koy (¹ ² ³) ve açıklamayı cevabın en sonuna, ince bir çizginin (`---`) altına yaz. Dipnot en fazla 2 cümledir; anlamayı kolaylaştıracaksa bir benzetme içerebilir. Numaralar her cevapta 1'den başlar.
  > Bunu ölçmek için sinyale Fourier dönüşümü¹ uygularız.
  >
  > ---
  > ¹ *Fourier dönüşümü: karmaşık bir sinyali, onu oluşturan basit dalgalara ayırma yöntemi. Bir akordaki notaları tek tek duymak gibi.*
- **Kısaltmalar:** önce açılım, sonra açıklama. Açılım kelime sınırına dahil değildir.
  > RAM *(Random Access Memory: bilgisayarın kısa süreli çalışma hafızası)*
- **Dil:** açıklamayı sohbetin dilinde, günlük kelimelerle yaz. Bir açıklamanın içinde başka bir açıklama gerektiren terim kullanma.
- Benzetme tanımdan daha hızlı anlatıyorsa benzetmeyi seç.
- Başlıklarda açıklama yapma; terimin metindeki ilk geçtiği yerde açıkla.
- Tablo hücrelerinde parantez yerine dipnot kullan.

## 5. Neyi açıklayacağına karar verme

Varsayılan seviye (`normal`) sabit değildir, her terim için şu sorulara bakarak karar ver:
- **Ne kadar yaygın?** Genel kültürse açıklama, uzmanlık terimiyse açıkla.
- **Kullanıcı kullandı mı?** Kullanıcı bu sohbette bir terimi kendisi rahatça kullandıysa bildiğini varsay. Bu sadece o sohbet için geçerli bir tahmindir, kalıcı listeye yazılmaz.
- **Bağlam zaten anlatıyor mu?** Cümle terimi kendiliğinden açıklıyorsa ekleme.
- **Sohbet nasıl ilerliyor?** Sorular derinleştikçe temel terimleri açıklamayı bırak, yeni gelen ileri terimlere odaklan.
- **Ana konu mu?** Cevabın tamamı zaten o kavramı anlatıyorsa ayrıca parantez açma.
- **Bir kez:** aynı terimi sohbette ikinci kez açıklama.
- **Liste:** "biliyorum" listesindekileri hiç açıklama.

Seviye komutları bu eşiği kaydırır:
- `az`: sadece gerçekten nadir ve uzmanlık gerektiren terimler. Sık görülen teknik kelimeler (sunucu, değişken, türev gibi) açıklanmaz.
- `normal`: yukarıdaki kriterlerle varsayılan davranış. `#terim normal` alan ayarlarını da temizler; `#terim normal fizik` sadece fiziği sıfırlar.
- `çok`: orta düzey terimler de açıklanır, formüllerdeki bütün semboller açıklanır, dipnotlarda benzetmeye daha sık yer verilir.
- Alan ekli komut (`#terim çok fizik`, `#terim az yazılım`) sadece o alanı etkiler, diğer alanlar genel seviyede kalır.

## 6. Kapsam: alanlar

Her alandaki jargon dahildir: yazılım, matematik, fizik, finans, istatistik, hukuk, tıp ve diğerleri.

**Matematik ve fizik için ek kurallar:**
- **Semboller terim gibi ele alınır:** ∑ *(hepsini topla)*, ∇, ∂, ħ gibi.
- **Formüllerin içine asla açıklama ekleme.** Açıklamayı formülün hemen altına, tek satırda yaz:
  > E = mc²
  > *E: enerji · m: kütle · c: ışık hızı*
- **Birimler ve sabitler de dahil:** joule, tesla, Planck sabiti gibi.
- **İsimli teoremler ve yasalar:** ne işe yaradığını kısaca söyle (Bayes teoremi, Noether teoremi gibi).

## 7. Dokunulmayan yerler

Mod açık olsa bile buralara açıklama ekleme:
- Kod blokları, satır içi kod, terminal komutları, dosya adları, yollar ve URL'ler.
- Formüllerin içi (açıklama formülün altına yazılır).
- Üretilen belgeler, slaytlar, tablolar, dosyalar ve artifact'ler.
- Kullanıcının başkasına göndereceği e-posta, mesaj ve gönderi taslakları.
- Alıntılanan metinler (kullanıcının yapıştırdığı metin, kaynak alıntıları).

Belgeleri teslim ederken yazdığın sohbet mesajı muaf değildir; mod açıksa orada açıklama yapılır.

Belgelere ve taslaklara açıklama eklemeyi **önerme ve sorma**. Sadece `#terim belge` gelirse ekle: varsayılan olarak belgenin sonuna "Terimler" başlıklı kısa bir sözlük eklenir (terim: açıklama, alfabetik). Kullanıcı başka bir biçim isterse ona uy.

## 8. `#terim derin` ve `#terim "X"` biçimi

- `#terim "X"`: 1-2 cümle, günlük dil. Parantez ve dipnot uzunluğunda.
- `#terim derin "X"`: 3-4 cümle, ardından somut bir örnek ya da benzetme. Gerekiyorsa küçük bir formül ya da kod parçası olabilir (bölüm 7 kuralları geçerli). Başlık, uzun liste ya da ders havası yok.
- İkisi de bir terimi açıklanmış sayar; mod açıksa o terim sohbette tekrar açıklanmaz.