# Sonuç ve Değerlendirme

Aşağıdaki açıklamalar, öğrencinin kendi değerlendirmesini oluşturmasına yardımcı olacak örnek yanıt taslaklarıdır.

## 1. Yapay zekâ neden her zaman doğru sonuç vermez?

Yapay zekâ, kendisine verilen verilerde öğrendiği örüntülerden yararlanarak tahminde bulunur. Eğitim verilerinin eksik olması, normal ve spam iletilerin birbirine benzemesi veya yeni spam yöntemlerinin ortaya çıkması gibi nedenlerle yanlış karar verebilir. Ayrıca e-postanın gerçek bağlamını her zaman bilemeyebilir.

## 2. Yüksek güven skoru sonucun kesinlikle doğru olduğunu gösterir mi?

Hayır. Yüksek güven skoru, modelin bir kararından ne kadar emin olduğunu ifade edebilir; ancak bu kararın kesin doğru olduğunu kanıtlamaz. Modelin güven skorları gerçek doğruluk oranlarıyla her zaman uyumlu olmayabilir.

## 3. Yanlış kararların azaltılması için neler yapılabilir?

- Daha çeşitli ve doğru etiketlenmiş eğitim verileri kullanılabilir.
- Model, daha önce görmediği e-postalardan oluşan test verileriyle değerlendirilebilir.
- Karar eşikleri, yanlış pozitif ve yanlış negatif oranlarına göre ayarlanabilir.
- Belirsiz e-postalar insan kontrolüne yönlendirilebilir.
- Kullanıcıların hata bildirimleri değerlendirilerek sistem düzenli olarak iyileştirilebilir.

## 4. Bu sistemde insan kontrolü neden önemlidir?

İnsan kontrolü, yapay zekânın yeterli bilgiye sahip olmadığı veya emin olamadığı durumlarda ek değerlendirme sağlar. Örneğin normal bir ders duyurusunun yanlışlıkla spam klasörüne gitmesi öğrencinin önemli bir bilgiyi kaçırmasına neden olabilir. İnsan incelemesi bu tür hataları azaltmaya yardımcı olabilir.

## Genel değerlendirme

İncelenen 200 e-postanın 30'u doğru biçimde spam, 144'ü doğru biçimde normal olarak sınıflandırılmıştır. Toplam 26 e-posta ise hatalı sınıflandırılmıştır.

Doğruluk = (30 + 144) / 200 = 174 / 200 = **%87**

Bununla birlikte gerçek spamların yalnızca %75'i yakalanmış ve spam olarak işaretlenen e-postaların yaklaşık %65,22'sinin gerçekten spam olduğu görülmüştür. Bu nedenle yalnızca genel doğruluk oranına bakmak yeterli değildir. Karar eşikleri ve insan kontrolü, farklı hata türlerini dikkate alacak şekilde tasarlanmalıdır.

## Kendi yorumum

Bu çalışmada yapay zekânın spam e-postaları tespit etmede yararlı olduğunu ama her zaman doğru karar vermediğini gördüm. Bence yüksek skor alan e-postalarda bile hata olabileceğini unutmamak gerekir. Emin olunmayan durumlarda insan kontrolü yapılması daha güvenilir sonuçlar sağlayabilir.
