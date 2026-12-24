# Görev 4 – Prompt Deneyi

* **Kullanılan Veri Seti Aralığı:** `0-2`

## 1. Kurgusal E-Postalar
* **Açıkça Spam:** "TEBRİKLER! 100.000 TL nakit ödül kazandınız. Hemen tıklayın: bit.ly/odul-al"
* **Normal:** "Merhaba, YZP105 quiz yönergesi Classroom'da paylaşıldı."
* **Belirsiz:** "Kütüphane hesabınız için lisans yenileme faturası oluştu, paneli kontrol edin."

## 2. Denenen Cevaplar (Orijinal Çıktılar)

### Basit Prompt ("Bu e-posta spam mi?")
* **Açıkça Spam:** Evet, spam.
* **Normal:** Hayır, normal e-posta.
* **Belirsiz:** Emin değilim, spam olabilir.

### Geliştirilmiş Prompt (Güvenlik analisti formatı)
* **Açıkça Spam:** Karar: SPAM | Güven: %99 | Gerekçe: Sahte ödül ve kısaltılmış şüpheli link.
* **Normal:** Karar: NORMAL | Güven: %95 | Gerekçe: Ders/Classroom bağlamı tutarlı.
* **Belirsiz:** Karar: BELIRSIZ | Güven: %55 | Gerekçe: Gönderen adresi ve fatura detayı net değil.

### 3. Prompt (Sadece Belirsiz E-Posta İçin)
* **Orijinal Yanıt:** Karar: BELIRSIZ | İnsan incelemesi gerekli. Bağlantı/ödeme iddiası var ama kurumsal alan adı doğrulanamıyor.

## 3. Kısa Yorum
* Basit prompt belirsiz e-postada yüzeysel kalırken, geliştirilmiş ve 3. prompt gerekçe ve insan kontrolü üretti.
