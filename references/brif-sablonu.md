# Alt ajan brif şablonu

Alt ajan konuşmayı görmez; bunu başka bir geliştiriciye iş devreder gibi yaz. Köşeli parantezleri doldur.

```text
Görev: [tek cümle, ne yapılacak]

Proje: [kök klasörün mutlak yolu]; dil/çatı: [ör. Python 3.12 + FastAPI]

Kabul ölçütleri:
1. [denetlenebilir ölçüt]
2. [...]

Testler: [test dosyalarının yolları]
Çalıştırma: [ör. pytest tests/test_users.py -q]
Bitirmeden önce testleri kendin çalıştır; hepsi geçene kadar devam et. (Alt ajanın kabuk/test çalıştırma izni yoksa bu satırı çıkar; testleri üst ajan çalıştırır.)

Dokunabileceğin dosyalar: [yollar ya da klasörler]
Dokunamayacakların: test dosyaları ([yollar]), [başka]. Bir testin yanlış olduğunu düşünüyorsan değiştirme, raporunda gerekçesiyle yaz.

Bağlam: [mevcut kodla ilgili bilmesi gerekenler, ilgili dosyalar, kullanılacak kalıplar]

Yapma: yeni bağımlılık ekleme ([izin verilenler hariç]), ilgisiz dosyaları yeniden biçimlendirme, kullanıcıya soru sorma (cevap yoksa makul olanı seç ve raporda belirt).

Bitince rapor et:
- Değiştirdiğin dosyalar
- Test sonucu (son çalıştırmanın özeti)
- Aldığın kararlar ve emin olmadığın noktalar
```

Geri bildirim turunda brifi baştan yazma; şunu gönder:

```text
Testler çalıştırıldı: [x/y geçti].
Başarısız: [test adı] — girdi [..], beklenen [..], gelen [..].
Hata çıktısı (ilgili kısım):
[...]
Ayrıca kodda gördüğüm sorun: [varsa, dosya:satır ve neden]
Testlere dokunmadan düzelt, testleri çalıştır, aynı biçimde raporla.
```
