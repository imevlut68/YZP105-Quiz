# Olasılık Hesaplamaları

Verilen tablodan toplam e-posta sayısı 200, gerçek spam sayısı 40, normal e-posta sayısı 160 ve spam olarak işaretlenen e-posta sayısı 46'dır.

## 1. Rastgele seçilen bir e-postanın spam olma olasılığı

Formül:

P(Gerçek spam) = Gerçek spam sayısı / Toplam e-posta sayısı

İşlem:

- Gerçek spam sayısı = 40
- Toplam e-posta sayısı = 200
- P(Gerçek spam) = 40 / 200 = 0,20
- 0,20 × 100 = **%20**

## 2. Gerçek bir spam e-postanın spam olarak işaretlenme olasılığı

Bu hesaplamada yalnızca gerçek spam e-postalar dikkate alınır.

P(İşaretlenen | Gerçek spam) = Doğru işaretlenen spam sayısı / Gerçek spam sayısı

İşlem:

- Doğru işaretlenen spam sayısı = 30
- Gerçek spam sayısı = 40
- P(İşaretlenen | Gerçek spam) = 30 / 40 = 0,75
- 0,75 × 100 = **%75**

Bu değer sistemin spam yakalama oranını gösterir.

## 3. Normal bir e-postanın yanlışlıkla spam olarak işaretlenme olasılığı

P(İşaretlenen | Normal) = Yanlış işaretlenen normal e-posta sayısı / Normal e-posta sayısı

İşlem:

- Yanlış işaretlenen normal e-posta sayısı = 16
- Normal e-posta sayısı = 160
- P(İşaretlenen | Normal) = 16 / 160 = 0,10
- 0,10 × 100 = **%10**

## 4. Spam olarak işaretlenen bir e-postanın gerçekten spam olma olasılığı

P(Gerçek spam | İşaretlenen) = Doğru işaretlenen spam sayısı / Spam olarak işaretlenen toplam e-posta sayısı

İşlem:

- Doğru işaretlenen spam sayısı = 30
- Spam olarak işaretlenen toplam e-posta sayısı = 30 + 16 = 46
- P(Gerçek spam | İşaretlenen) = 30 / 46 ≈ 0,652174
- 0,652174 × 100 ≈ **%65,22**

## Sonuç tablosu

| İstenen olasılık | İşlem | Sonuç |
|---|---|---:|
| Bir e-postanın gerçek spam olması | 40 / 200 | %20 |
| Gerçek spamın işaretlenmesi | 30 / 40 | %75 |
| Normal e-postanın yanlış işaretlenmesi | 16 / 160 | %10 |
| İşaretlenen e-postanın gerçek spam olması | 30 / 46 | %65,22 |

İkinci ve dördüncü olasılıklar birbirinden farklıdır; çünkü koşul olarak alınan e-posta grupları farklıdır.
