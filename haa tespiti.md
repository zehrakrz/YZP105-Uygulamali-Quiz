
# Görev 2 – Yapay Zekânın Hatalarını Bulma

* **Kullanılan Veri Seti Aralığı:** `0-2` (Toplam: 200, Gerçek spam: 40, Spam işaretlenen: 46, FN: 10, TP: 30, FP: 16, TN: 144)

---

## 1. "Toplam e-posta sayısının tamamı doğru sınıflandırılmıştır."
* **Değerlendirme:** **Yanlış**
* **Neden:** Sınıflandırma sistemlerinde pratikte hem kaçırılan spamlar (FN) hem de yanlışlıkla spam sayılan normal e-postalar (FP) bulunur.
* **Düzeltilmiş ifade:** E-postaların tamamı değil, yalnızca belirli bir kısmı doğru sınıflandırılmıştır; kalan kısım hatalı sınıflandırma içerir.
* **Veri setiyle doğrulama:** Doğru sınıflandırılan toplam sayı `TP + TN = 30 + 144 = 174` e-postadır (`%87`). Hatalı sınıflandırılan `FN + FP = 10 + 16 = 26` e-posta (`%13`) vardır.

## 2. "Gerçek spamların tespit edilme olasılığı ile spam olarak işaretlenen bir e-postanın gerçekten spam olma olasılığı her zaman aynıdır."
* **Değerlendirme:** **Yanlış**
* **Neden:** Bu iki metrik farklı koşullu olasılıklardır (Recall ve Precision) ve paydaları farklıdır; eşit olmaları zorunlu değildir.
* **Düzeltilmiş ifade:** Gerçek spamların tespit edilme olasılığı (`TP / Gerçek spam`) ile spam olarak işaretlenen bir e-postanın gerçekten spam olma olasılığı (`TP / Spam işaretlenen`) genellikle farklıdır ve yalnızca özel durumlarda tesadüfen eşit olabilir.
* **Veri setiyle doğrulama:** Tespit edilme olasılığı `30 / 40 = %75`, spam olarak işaretlenenlerin gerçekten spam olma olasılığı `30 / 46 ≈ %65,22`'dir.

## 3. "Bir model %95 güven skoru veriyorsa yanlış karar verme ihtimali bulunmaz."
* **Değerlendirme:** **Yanlış**
* **Neden:** Güven skoru kesinlik değil, modelin tahminine ilişkin olasılıksal bir göstergedir; kalibrasyon bozukluğu, veri kayması veya yanıltıcı içeriklerde yüksek skorlu hatalar görülebilir.
* **Düzeltilmiş ifade:** %95 güven skoru, modelin bu tahmini yüksek olasılıkla doğru gördüğünü gösterir; ancak sıfır hata garantisi vermez.
* **Veri setiyle doğrulama:** Bu ifade doğrudan olasılık/kalibrasyon mantığıyla ilgilidir; veri setindeki `10` FN ve `16` FP, sistemin hata payının sürdüğünü gösterir.

## 4. "Normal bir e-postanın yanlışlıkla spam klasörüne gönderilmesi önemsizdir."
* **Değerlendirme:** **Yanlış**
* **Neden:** Yanlış pozitifler (FP) sınav duyurusu, burs/başvuru bildirimi, fatura veya iş teklifi gibi kritik mesajların kaçırılmasına yol açabilir.
* **Düzeltilmiş ifade:** Normal e-postaların yanlışlıkla spam klasörüne düşmesi kullanıcı ve kurum açısından ciddi sonuçlar doğurabilecek önemli bir hatadır.
* **Veri setiyle doğrulama:** `0-2` veri setinde `16` normal e-posta (`%10` FPR) yanlışlıkla spam olarak işaretlenmiştir.

## 5. "Yapay zekâ sistemlerinde insan kontrolüne ihtiyaç yoktur."
* **Değerlendirme:** **Yanlış**
* **Neden:** Sınırda kalan skorlar, belirsiz/aldatıcı e-postalar ve yüksek etkili kararlar için denetim ve geri bildirim döngüsü (human-in-the-loop) gerekir.
* **Düzeltilmiş ifade:** Yapay zekâ otomasyon sağlayabilir; ancak belirsiz, riskli veya itiraz edilen durumlarda insan kontrolü gereklidir.
* **Veri setiyle doğrulama:** Veri setindeki `26` hatalı sınıflandırma (`10` FN + `16` FP), tam otonom filtrelemenin tek başına kusursuz olmadığını gösterir.
