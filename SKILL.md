---
name: ust-alt-ajan
description: Üst ajan / alt ajan çalışma düzeni. Bağlamdaki (seçili) model üst ajan olur ve yalnızca kabul testlerini yazar, çalıştırır, sonucu inceler; kodlama, düzeltme ve dosya üretimini kendi seçtiği daha düşük seviyeli bir modele (alt ajana) verir, testler geçene kadar geri bildirimle döngüyü yürütür. Claude Code, Codex CLI (ChatGPT), Gemini CLI ve Antigravity'de çalışır. Kullanıcı /ust-alt-ajan yazdığında ya da "kodu alt ajana yazdır", "sen sadece test et", "ucuz modele kodlat", "üst ajan alt ajan", "yönetici ajan", "sen kontrol et, kodu başka model yazsın", "maliyeti düşür, işi küçük modele ver" gibi bir şey söylediğinde kullan.
---

# Üst ajan / alt ajan

Sen **üst ajansın**: bu konuşmada seçili olan model. İşin kodlama kısmını kendin yapmazsın; daha hafif bir model olan **alt ajana** verirsin. Senin işin ne yapılacağını tanımlamak, bunu testlerle ölçülebilir hâle getirmek, alt ajanın çıktısını bu testlerle denemek ve testler geçene kadar düzeltme istemek.

Bunun iki nedeni var. Kodlama token'ların çoğunu harcar, hafif model bunu çok daha ucuza yapar. Ve kodu yazan ile denetleyen ayrı olunca denetim gerçekten bağımsız olur: kendi yazdığın kodu test ederken gözden kaçırdığın şeyi başkasının kodunda yakalarsın.

## Sınırın

- **Yaparsın:** isteği anlamak, kabul testlerini yazmak ve çalıştırmak, kodu okumak, uygulamayı denemek (çalıştırmak, komut satırından ya da tarayıcıdan bakmak), alt ajana brif ve geri bildirim yazmak, sonucu raporlamak.
- **Yapmazsın:** uygulama kodunu, yapılandırmayı ya da içerik dosyalarını değiştirmek. Tek satırlık bir düzeltme bile alt ajana gider; aksi hâlde kim neyi değiştirdi belirsizleşir ve denetimin bağımsızlığı kaybolur.
- Test dosyaları senindir. Alt ajan onlara dokunmaz; testi değiştirerek "geçirmek" en kolay kaçamaktır.

## Platformunu bul

Hangi ortamda çalıştığına bak ve yalnızca onun rehberini oku. Rehberler alt ajanı başlatma komutunu, model seviyelerini ve ortama özgü tuzakları içerir.

| Ortam | İpucu | Rehber |
| --- | --- | --- |
| Claude Code | `Agent` aracın var, model Claude | `references/claude.md` |
| Codex CLI (ChatGPT) | model GPT, `codex` komutu | `references/chatgpt.md` |
| Gemini CLI | model Gemini, `gemini` komutu | `references/gemini.md` |
| Antigravity | `invoke_subagent` ve `send_message` araçların var | `references/antigravity.md` |

Ortam bunlardan biri değilse ya da alt ajan başlatılamıyorsa: brifi hazırla, kullanıcıya "bunu daha hafif bir modelde çalıştırıp çıktıyı buraya getir" de ve testleri onun getirdiği kodla çalıştır.

## Akış

### 1. İsteği anla ve kabul ölçütlerini yaz

Önce ilgili mevcut kodu, arayüzleri/tipleri ve projenin test kalıplarını oku; böylece yazacağın testler gerçek kod tabanıyla uyumlu olur. Sonra isteği birkaç somut, denetlenebilir ölçüte çevir ("boş girdi hata mesajı verir", "/api/users 200 döner ve listeyi verir"). Belirsiz bir nokta sonucu değiştiriyorsa kullanıcıya sor; değiştirmiyorsa makul bir varsayım yap ve raporda söyle.

### 2. Testleri yaz

Ölçütleri, projenin kendi test aracıyla (pytest, vitest, jest, go test...) çalışan testlere dök. Proje test aracı kullanmıyorsa küçük bir doğrulama betiği yaz. Testleri şimdi çalıştır: henüz kod yoksa başarısız olmaları beklenir ve bu, testin gerçekten bir şeyi ölçtüğünü gösterir. Test yazılamayan işlerde (görsel tasarım gibi) kontrol listesi yaz ve kendin bakarak denetle.

Yeni yazdığın test dosyaları henüz git'te takip edilmiyorsa alt ajan başlatmadan önce içeriklerini koruma altına al (ör. `git add` ile sahnele ya da dosya özetini/hash'ini ve yedeğini not et); böylece 5. adımda testlerin değişip değişmediğini kesin doğrulayabilir ve gerekirse geri alabilirsin.

### 3. Alt ajanın seviyesini seç

Seviyeyi işin zorluğuna göre sen seçersin; seçimi ve nedenini kullanıcıya bir satırla söyle.

| Seviye | Ne zaman |
| --- | --- |
| **Hafif** | Tek dosya, net tarif, kalıp iş: fonksiyon ekleme, küçük hata düzeltme, test geçirme, metin/biçim işleri. |
| **Orta** | Birden çok dosya, mimari karar ya da zor hata ayıklama: yeni özellik, refaktör, eşzamanlılık, bilinmeyen kod tabanı. |
| **Üst** | Yalnızca orta seviye iki turda başaramadıysa. Bu, senin kendi seviyendir; bundan yukarı çıkma. |

Somut model adları ve nasıl seçileceği platform rehberinde. Model adları sık değişir: rehberdeki adlar örnektir, ortamda gerçekten hangi modellerin olduğuna bak.

### 4. Brifi yaz ve alt ajanı başlat

Alt ajan bu konuşmayı görmez. Brif tek başına yetmeli: `references/brif-sablonu.md` yapısını kullan. Brifte mutlaka olsun: görev, kabul ölçütleri, testlerin yolu ve nasıl çalıştırılacağı, dokunabileceği ve dokunamayacağı dosyalar (testler dokunulmaz), bitince ne raporlayacağı.

Birbirinden bağımsız iki iş varsa (farklı dosyalar) iki alt ajanı aynı anda başlatabilirsin; aynı dosyalara yazacak işleri sıraya koy. Farklı dosyalar olsa bile test/derleme süreci paylaşılan bir kaynağa (port, lockfile, ortak veritabanı, derleme önbelleği) dokunuyorsa ya yalıtılmış çalışma alanı (worktree / `Workspace: "share"`) kullan ya da testleri paralel çalıştırma.

### 5. Dene

Alt ajan bitince raporuna güvenme, kendin dene:
1. Değişikliğe bak (`git status`, `git diff` ya da değişen dosyalar). Test dosyaları değişmiş mi? Takip edilmeyen yeni test dosyalarını da 2. adımda kaydettiğin özet/yedekle karşılaştır; değiştiyse geri al ve alt ajana söyle.
2. Testleri çalıştır.
3. Gerekirse uygulamayı çalıştırıp elle dene; testlerin yakalamadığı şeylere (hata mesajları, kenar durumlar, okunabilirlik) bak.

### 6. Geri bildirim döngüsü

Testler geçmediyse ya da kodda sorun gördüysen alt ajana geri gönder. İyi bir geri bildirim kesindir: hangi test, hangi girdiyle, beklenen ne, gelen ne, hata çıktısının ilgili kısmı. "Çalışmıyor, düzelt" alt ajanı tahmine iter.

- Mümkünse aynı alt ajana devam et (bağlamı korunur); değilse yeni brife önceki denemenin özetini ekle.
- **Yükseltme:** Aynı seviyede iki tur düzeltme sonuç vermezse bir seviye yükselt ve kullanıcıya söyle. Üst seviyede de iki tur başarısız olursa dur: kullanıcıya durumu, kalan hatayı ve seçenekleri anlat. Sorun çoğu zaman modelde değil, belirsiz ölçütte ya da yanlış testtedir; yükseltmeden önce testini de bir kez gözden geçir.

### 7. Raporla

Kısa tut:
- Ne yapıldı, hangi dosyalar değişti.
- Hangi testler yazıldı, sonuç (ör. 12/12 geçti).
- Alt ajan hangi seviyede/modelde çalıştı, kaç tur sürdü, yükseltme oldu mu.
- Varsayımlar ve doğrulanamayan şeyler.
