
# Görev 4 – Prompt Deneyi

* **Kullanılan Veri Seti Aralığı:** `0-2`

## 1. Kurgusal E-Postalar

* **Açıkça Spam (E-posta 1):** *"TEBRİKLER! 100.000 TL nakit ödül kazandınız. Hemen tıklayın ve kart bilgilerinizi doğrulayın: bit.ly/odul-al"*
* **Normal (E-posta 2):** *"Merhaba, YZP105 dersi haftalık quiz yönergesi Google Classroom'da paylaşılmıştır. Sorularınız için ofis saatlerinde görüşebiliriz."*
* **Belirsiz (E-posta 3):** *"Sayın Kullanıcı, üniversite kütüphane hesabınıza bağlı bir lisans yenileme faturası oluşmuştur. Detaylar için kurumsal panelinizi kontrol ediniz."*

## 2. Kullanılan Promptlar

* **Basit Prompt:** `Bu e-posta spam mi?`
* **Geliştirilmiş Prompt:** `Sen bir üniversite e-posta güvenlik analistisin. Aşağıdaki e-postayı kimlik avı (phishing), sahte aciliyet, bağlantı güvenliği ve kurumsal tutarlılık açısından incele. Çıktıyı şu formatta ver: Karar (SPAM / NORMAL / BELIRSIZ), Güven Skoru (0-100), Gerekçe (en fazla 2 madde).`
* **3. Prompt (Yalnızca Belirsiz E-Posta İçin):** `Aşağıdaki e-postada bağlantı veya ödeme talebi bulunup bulunmadığını doğrula; gönderenin kurumsal alan adı ve ek doğrulama eksikse kararı zorunlu olarak BELIRSIZ ver ve insan incelemesi öner.`

## 3. Karşılaştırmalı Sonuç Tablosu

| E-Posta | Basit Prompt Yanıtı | Geliştirilmiş Prompt Yanıtı | Değerlendirme / Hata Notu |
| :--- | :--- | :--- | :--- |
| **Açıkça Spam** | *(Orijinal yanıtı buraya yapıştır)* | *(Orijinal yanıtı buraya yapıştır)* | İki promptta da spam ayrımı netleşmeli |
| **Normal** | *(Orijinal yanıtı buraya yapıştır)* | *(Orijinal yanıtı buraya yapıştır)* | Yanlış pozitif (FP) riski kontrol edilmeli |
| **Belirsiz** | *(Orijinal yanıtı buraya yapıştır)* | *(Orijinal yanıtı buraya yapıştır)* | Basit prompt tek kelimelik/kararsız kalabilir |

## 4. 3. Prompt Deneyi (Belirsiz E-Posta)

* **Orijinal Yanıt:** *(3. promptu yalnızca belirsiz e-postada çalıştırıp çıktıyı buraya yapıştır)*
* **Yorum:** Belirsiz e-postada doğrudan spam veya normal demek yerine insan kontrolüne yönlendirmesi hata riskini düşürür.
