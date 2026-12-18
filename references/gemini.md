# Gemini CLI rehberi

Gemini CLI'ın yerleşik alt ajanları deneysel ve varsayılan olarak ana oturumun modelini miras alıyor; bu yüzden en sağlam yol, alt ajanı modeli açıkça verilmiş ayrı bir başsız süreç olarak başlatmak. Önce `gemini --help` ile sürümünün bayraklarını doğrula.

## Yol 1 (önerilen): başsız alt süreç

```bash
cd "<proje kökü>"
gemini -m <model> --approval-mode auto_edit -p "<brif>"
```

- `-p` başsız (etkileşimsiz) çalıştırır, `-m` modeli seçer.
- `--approval-mode auto_edit` dosya düzenlemelerini onaysız yapar; testleri çalıştırmak için kabuk komutu izni de gerekiyorsa sürümünde `--yolo` ya da `--approval-mode yolo` vardır, ama bu her komutu onaysız çalıştırır: yalnızca kullanıcı buna izin verdiyse kullan. Kabuk izni yoksa briften "testleri kendin çalıştır" satırını çıkar; testleri üst ajan olarak sen çalıştır.
- Brif uzunsa standart girdiden ver: `gemini -m <model> -p "Aşağıdaki brifi uygula." < brif.txt`.
- Yapılandırılmış çıktı için `--output-format json`; son yanıt alt ajanın raporudur.

## Yol 2: yerleşik alt ajan

Sürümünde alt ajanlar açıksa, `.gemini/agents/` altındaki alt ajan tanımına `model:` alanını yazarak onu belirli bir modele sabitleyebilirsin (yazmazsan ana modeli miras alır). Bunu kullanıcının projesine kalıcı dosya eklemek demek olduğu için önce sor; tek seferlik işler için Yol 1 daha temiz.

## Seviyeler

Gemini CLI `flash`, `pro` gibi takma adları kabul eder; güncel model adları için `/model` ya da Google belgelerine bak.

| Seviye | Model |
| --- | --- |
| Hafif | `flash-lite` ya da ailenin en hafif Flash modeli |
| Orta | `flash` (ailenin güncel Flash modeli) |
| Üst | Üst ajanın kendi modeli (genelde `pro`) |

Seçtiğin modeli kullanıcıya yaz; takma ad tanınmazsa tam model adını dene.
