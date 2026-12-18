# Claude Code rehberi

## Alt ajanı başlatma

`Agent` aracını kullan:
- `subagent_type`: `"general-purpose"`
- `model`: seviyeye göre aşağıdaki tablodan
- `description`: 3–5 kelime
- `prompt`: brif (`brif-sablonu.md`)

Aynı alt ajana geri bildirim göndermek için `SendMessage` (araç listesinde varsa; ertelenmişse `ToolSearch` ile `select:SendMessage` yükle) ile alt ajanın kimliğine yaz. Yoksa yeni bir `Agent` çağrısında önceki denemenin özetini brife ekle.

Alt ajanlar arka planda çalışıyorsa bitince bildirim gelir; bu sırada yoklama yapma.

## Seviyeler

| Seviye | `model` değeri | Not |
| --- | --- | --- |
| Hafif | `haiku` | En ucuz ve hızlı. |
| Orta | `sonnet` | Çoğu kodlama işi için yeterli. |
| Üst | `opus` | Yalnızca yükseltmede; üst ajan zaten opus ise bundan yukarısı yok. |

Üst ajan sonnet ise "üst" seviye sonnet'tir; alt ajanı kendinden yüksek bir modelle başlatma. Alt ajan üst ajanla aynı modelse yine de iş bölümü (kodu o yazar, sen denetlersin) korunur.

## Claude Code dışında

Terminalde `claude` komutu varsa (ör. başka bir ajanın içinden) alt ajanı başsız modda başlatabilirsin:

```bash
claude -p --model haiku --permission-mode acceptEdits "<brif>"
```

Brif uzunsa (veya Windows/PowerShell tırnak sorunlarından kaçınmak için) bir dosyaya yazıp standart girdiden ver: `claude -p --model haiku --permission-mode acceptEdits < brif.txt`. İzin modu alt ajanın dosya düzenlemesine izin verir; test komutlarını da çalıştırması gerekiyorsa `--allowedTools` (ör. `--allowedTools "Edit,Write,Read,Bash(pytest:*)"`) ile yalnızca gerekli komutlara izin ver ya da kabuk izni vermeden testleri üst ajan olarak sen çalıştır.
