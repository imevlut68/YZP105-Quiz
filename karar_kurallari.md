# Karar Kuralları ve Spam Skoru

Spam skoru 0 ile 100 arasında bir yüzde değeridir. Bu çalışma için aşağıdaki örnek karar eşikleri seçilmiştir.

## Karar aralıkları

| Spam skoru (s) | Karar |
|---|---|
| %80 ≤ s ≤ %100 | Doğrudan spam klasörüne gönder |
| %40 ≤ s < %80 | İnsan kontrolüne yönlendir |
| %0 ≤ s < %40 | Gelen kutusunda bırak |

Bu aralıklar birbirini dışlar ve bütün geçerli skorları kapsar.

## Beş e-postaya uygulanması

| E-posta | Spam skoru | Karar |
|---|---:|---|
| A | %95 | Doğrudan spam klasörüne gönder |
| B | %72 | İnsan kontrolüne yönlendir |
| C | %42 | İnsan kontrolüne yönlendir |
| D | %15 | Gelen kutusunda bırak |
| E | %83 | Doğrudan spam klasörüne gönder |

Sonuç olarak iki e-posta spam klasörüne, iki e-posta insan kontrolüne ve bir e-posta gelen kutusuna yönlendirilir.

## Eşiklerin gerekçesi

- **%80 ve üzeri:** Yüksek spam skoru verilen iletiler otomatik spam filtresine alınır. Ancak yüksek skor kesin doğruluk anlamına gelmez.
- **%40 ile %80 arası (80 hariç):** Belirsiz sonuçlarda insan kontrolü, normal e-postaların kaybolması ve spam e-postaların gözden kaçması riskini azaltmaya yardımcı olabilir.
- **%40 altı:** Düşük spam skoru verilen e-postalar gelen kutusunda bırakılır.

Bu eşikler, örnek bir karar politikasıdır. En iyi eşikler oldukları deneysel olarak gösterilmemiştir. Gerçek bir uygulamada doğrulama verileri, yanlış kararların maliyeti ve insan kontrolü kapasitesi dikkate alınarak yeniden ayarlanmalıdır.
