# Codex CLI (ChatGPT) rehberi

Codex'in sürümleri arasında alt ajan özellikleri değişti; aşağıda en sağlamdan başlayarak iki yol var. Önce `codex --version` ve `codex exec --help` ile elindeki sürümün bayraklarını doğrula.

## Yol 1 (önerilen): başsız alt süreç

Alt ajanı ayrı bir `codex exec` süreci olarak başlat. Model ve akıl yürütme düzeyini açıkça verdiğin için hangi seviyede çalıştığı kesin olur.

```bash
codex exec \
  -m <model> \
  -c model_reasoning_effort=<low|medium|high> \
  --sandbox workspace-write \
  --cd "<proje kökü>" \
  "<brif>"
```

- Brif uzunsa bir dosyaya yaz ve standart girdiden ver: `codex exec ... - < brif.txt` (sürümün `-` ile stdin okumayı destekliyor mu, `--help`'e bak).
- Akıl yürütme düzeyini ayrıca vermek önemli: bazı sürümlerde yalnızca modeli vermek çaba düzeyini ayarlamaz.
- `--sandbox workspace-write` alt ajanın yalnızca proje klasörüne yazmasına izin verir; ağ erişimi kapalı olabilir. Bağımlılık kurması gerekiyorsa bunu kullanıcıyla konuş.
- Çıktıyı izlemek için `--json` ekleyebilirsin; son mesaj alt ajanın raporudur.
- Geri bildirim turunda elindeki sürüm `codex exec resume` destekliyorsa aynı oturuma devam et; desteklemiyorsa yeni `codex exec` çağrısında önceki denemenin kısa özetini geri bildirim şablonunun başına ekle.

## Yol 2: yerleşik alt ajan

Sürümün yerleşik alt ajan (spawn) aracını sunuyorsa ve bu araç model ile akıl yürütme düzeyini parametre olarak alıyorsa onu kullanabilirsin. İkisini de açıkça ver; verilmezse alt ajan üst ajanın modelini miras alır ve maliyet düşmez. Emin değilsen Yol 1'i kullan.

## Seviyeler

Model adları sık değişir. Ortamdaki güncel listeye bak (`codex` içinde `/model`, OpenAI belgeleri ya da `~/.codex/config.toml`). Seçim mantığı:

| Seviye | Model | Akıl yürütme |
| --- | --- | --- |
| Hafif | Ailenin "mini" modeli (ör. `gpt-5-mini` benzeri) | `low` |
| Orta | Ailenin kodlamaya ayarlı ana modeli | `medium` |
| Üst | Üst ajanın kendi modeli | `high` |

Hangi modeli seçtiğini ve neden seçtiğini kullanıcıya yaz; model ortamda yoksa bir alttakine ya da üsttekine geç ve bunu söyle.
