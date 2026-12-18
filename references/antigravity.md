# Antigravity rehberi

## Alt ajanı başlatma

`invoke_subagent` aracını kullan:
- `TypeName`: `"self"` (alt ajanın dosya düzenleme ve komut çalıştırma araçlarına erişmesi için)
- `Model`: seviyeye göre aşağıdaki tablodan
- `Role`: 2–5 kelime (ör. `"Auth Endpoint Coder"`)
- `Prompt`: brif (`brif-sablonu.md`)
- `Workspace`: tek alt ajan ya da sıralı iş için `"inherit"`; birbirinden bağımsız paralel işler aynı repoda çakışmasın diye `"share"` (veya tam yalıtım için `"branch"`)

Aynı alt ajana geri bildirim göndermek için `send_message` aracını dönen `conversationId` ile kullan; böylece alt ajanın bağlamı korunur.

Alt ajan arka planda çalışır ve bitince bildirim gelir; yoklama yapma.

## Seviyeler

| Seviye | `Model` değeri | Not |
| --- | --- | --- |
| Hafif | `flash_lite` | En ucuz ve hızlı; küçük, net işler için. |
| Orta | `flash` | Çoğu kodlama işi için yeterli. |
| Üst | `pro` (veya `inherit`) | Yalnızca yükseltmede; üst ajanın kendi seviyesinden yukarı çıkma. |

Üst ajan zaten `flash` seviyesindeyse "üst" seviye `inherit` olur; alt ajanı kendinden yüksek bir modelle başlatma. Hangi modeli seçtiğini ve nedenini kullanıcıya bir satırla yaz.
