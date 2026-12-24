# YZP105 - Quiz: Yapay Zekâ ile Spam E-posta Tespiti

## Problem senaryosu

Bir üniversitede 200 e-posta üzerinde spam tespiti yapan bir yapay zekâ sisteminin sonuçları incelenmiştir.

| E-posta türü | Spam işaretlenen | Spam işaretlenmeyen | Toplam |
|---|---:|---:|---:|
| Gerçek spam | 30 | 10 | 40 |
| Normal e-posta | 16 | 144 | 160 |
| **Toplam** | **46** | **154** | **200** |

## Sistemin amacı

Sistem, istenmeyen e-postaları belirleyerek spam klasörüne yönlendirmeyi ve normal e-postaların gelen kutusuna ulaşmasını sağlamayı amaçlar. Böylece gereksiz iletiler azaltılır ve kullanıcıların şüpheli içeriklerle karşılaşma olasılığı düşürülür.

## Girdiler ve çıktılar

- **Girdiler:** E-postanın konu başlığı, mesaj içeriği, gönderen bilgileri ve varsa bağlantı ya da eklerle ilgili özellikler.
- **Çıktılar:** E-postanın spam veya normal olarak sınıflandırılması; sistem destekliyorsa ayrıca spam olasılığını ya da güvenini ifade eden bir skor.

Bu girdiler, böyle bir sistemin kullanabileceği örnek özelliklerdir; problemde gerçek modelin ayrıntıları verilmemiştir.

## Hatalı kararlar

- **Yanlış negatif:** 10 gerçek spam e-posta spam olarak işaretlenmemiştir.
- **Yanlış pozitif:** 16 normal e-posta yanlışlıkla spam olarak işaretlenmiştir.

İlk hata istenmeyen iletilerin gelen kutusuna ulaşmasına, ikinci hata ise önemli ve normal iletilerin gözden kaçmasına neden olabilir.

## Çalışmanın bölümleri

1. [Olasılık hesaplamaları](hesaplamalar.md)
2. [Karar kuralları ve eşikler](karar_kurallari.md)
3. [Temel ve iyileştirilmiş prompt deneyleri](prompt_deneyleri.md)
4. [Sonuç ve değerlendirme](sonuc.md)

Prompt deneylerinde gerçek kişisel veya gizli bilgiler kullanılmamıştır. Örnekler kurgusaldır.
