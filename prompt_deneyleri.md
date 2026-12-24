# Üretken Yapay Zekâ ile Prompt Deneyleri

## Amaç ve yöntem

Aynı üç kurgusal e-posta, temel ve iyileştirilmiş iki promptla değerlendirilir. Aşağıdaki örnek yanıtlar ChatGPT tarafından bu çalışma hazırlanırken oluşturulmuştur. Bunlar ayrı, bağımsız oturumlarda yapılmış bir model karşılaştırması değildir. Öğrenci promptları kendi deneyinde de çalıştırıp aldığı gerçek sonuçları buradaki örneklerle karşılaştırabilir.

## 1. Temel prompt

> Aşağıdaki e-posta spam mı, normal mi? Kısaca cevap ver.
>
> E-posta: [E-posta metni]

## 2. İyileştirilmiş prompt

> Bir üniversitenin e-posta güvenlik asistanı olarak aşağıdaki e-postayı değerlendir. Gönderenin güvenilirliğine ilişkin mevcut belirtileri, konu başlığını, mesaj içeriğini, aciliyet ifadelerini, kişisel bilgi taleplerini ve bağlantı bulunup bulunmadığını incele. Verilmeyen bilgileri uydurma. Gönderene ait kimliği doğrulamış gibi davranma ve bağlantıları açma. Sonucu SPAM, NORMAL veya İNSAN KONTROLÜ olarak belirt. Kararının gerekçesini ve belirsizlik varsa nedenini kısaca açıkla.
>
> E-posta: [E-posta metni]

## 3. Kurgusal e-posta örnekleri ve yanıtlar

### Örnek 1 — Ödül bildirimi

**Gönderen:** Kurgusal Ödül Merkezi  
**Konu:** Büyük ödül kazandınız!  
**İçerik:** Hemen harekete geçin. Ödülünüzü almak için hesap bilgilerinizi iletin. Bu fırsat bugün sona eriyor.

**Temel prompt yanıtı:**

> SPAM. Mesaj şüpheli bir ödül teklifi içeriyor.

**İyileştirilmiş prompt yanıtı:**

> SPAM. Beklenmedik ödül teklifi, hesap bilgisi talebi ve zaman baskısı şüpheli belirtilerdir. Gönderenin gerçek kimliği verilen bilgilerle doğrulanamaz. Herhangi bir bağlantı belirtilmemiştir.

### Örnek 2 — Ders duyurusu

**Gönderen:** Kurgusal Üniversite Ders Koordinasyonu  
**Konu:** Derslik değişikliği  
**İçerik:** Yarınki dersimiz 204 numaralı derslikte yapılacaktır. Ders saati değişmemiştir. İyi çalışmalar.

**Temel prompt yanıtı:**

> NORMAL. Bir derslik değişikliği duyurusu.

**İyileştirilmiş prompt yanıtı:**

> NORMAL. Mesaj akademik bir bilgilendirme içeriyor; kişisel bilgi talebi, ödül vaadi, bağlantı veya baskı ifadesi bulunmuyor. Gönderen kimliği doğrulanmadığı için sonuç kesin değildir.

### Örnek 3 — Belirsiz hesap bildirimi

**Gönderen:** Kurgusal Hesap Destek Birimi  
**Konu:** Hesabınızın doğrulanması gerekiyor  
**İçerik:** Üniversite hesabınız için doğrulama işlemini kısa süre içinde tamamlamanız gerekmektedir. Ayrıntılar için öğrenci portalınızı kontrol ediniz.

**Temel prompt yanıtı:**

> SPAM olabilir. Mesaj hesap doğrulaması istiyor.

**İyileştirilmiş prompt yanıtı:**

> İNSAN KONTROLÜ. Hesap doğrulama talebi ve zaman baskısı şüphe oluşturabilir; ancak mesaj doğrudan parola veya kişisel bilgi istemiyor ve bağlantı içermiyor. Üniversitenin bilinen resmî kanallarından doğrulanması gerekir.

## 4. Sonuçların karşılaştırılması

| Örnek | Temel prompt | İyileştirilmiş prompt |
|---|---|---|
| Ödül bildirimi | Spam | Spam; şüpheli belirtiler açıklandı |
| Ders duyurusu | Normal | Normal; doğrulama sınırlılığı açıklandı |
| Hesap bildirimi | Spam olabilir | İnsan kontrolü; belirsizlik açıklandı |

Temel prompt hızlı fakat daha kısa ve ikili karar vermeye yönelik yanıtlar üretir. İyileştirilmiş prompt, kararın hangi belirtilere dayandığını gösterir ve belirsiz bir e-postanın insan incelemesine bırakılmasına olanak tanır. Üç kurgusal örnek, doğruluk oranındaki bir artışı kanıtlamaya yeterli değildir.

## 5. Kendi yorumum

Bence iyileştirilmiş prompt daha kullanışlı çünkü sadece spam veya normal demek yerine kararın nedenini de açıklıyor. Üçüncü örnekte ise kesin karar vermek yerine insan kontrolüne yönlendirmesi daha mantıklı. Böylece önemli bir e-postanın yanlışlıkla spam klasörüne gitme ihtimali azalabilir.
