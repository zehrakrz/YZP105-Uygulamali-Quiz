
# Görev 5 – Bireysel Değerlendirme

* **Kullanılan Veri Seti Aralığı:** `0-2` (Toplam: 200, TP: 30, FP: 16, TN: 144, FN: 10)

## 1. Hesaplamalar Sırasında Beni Şaşırtan Sonuç
* Recall değerinin **%75** (`30 / 40`) çıkmasına karşın, spam olarak işaretlenen e-postaların gerçekten spam olma oranının (Precision) **%65,22** (`30 / 46`) kalması dikkat çekiciydi.
* Sistemin genel doğruluğu **%87** (`174 / 200`) görünse de **16** normal e-postanın (`%10` FPR) yanlışlıkla spam klasörüne düşmesi, "yüksek doğruluk = hatasız sistem" algısının yanıltıcı olduğunu gösterdi.

## 2. Yapay Zekânın Yetersiz Bulduğum Cevabı
* Basit promptla yapılan ilk denemelerde belirsiz veya kurumsal görünümlü e-postalarda yeterli gerekçe ve risk ayrımı sunulmaması yetersizdi.
* Tek kelimelik ya da kesin yargılı yanıtlar, özellikle sınırda kalan skorlarda (`%52`, `%67`) denetlenebilir bir karar izi bırakmıyor.

## 3. İnsan Kontrolünün Gerekli Olduğu Durum
* Üniversite e-posta sisteminde **sınav tarihi, ders kaydı, burs/başvuru veya resmi fatura** içeren ve spam skoru **%45–%84** bandında (örneğin `C: %67` veya `D: %52`) kalan e-postalarda doğrudan otomatik silme/engelleme yerine insan kontrolü şarttır.
* Yanlış pozitifin (FP) akademik veya mali kayıp doğurabileceği durumlarda son karar kullanıcıya veya yetkili birime bırakılmalıdır.

## 4. Sistemi Geliştirme İmkânım Olsaydı İlk Değiştireceğim Şey
* İlk olarak **karar mekanizmasındaki eşik bantlarını ve belirsizlik katmanını** değiştirirdim: tek bir spam/normal eşiği yerine **İnsan Kontrolü** kuyruğu, gönderen alan adı/kimlik avı doğrulaması ve zorunlu gerekçe çıktısı eklerdim.
* Ardından `FP` ve `FN` olarak yakalanan e-postaları geri bildirim döngüsüyle (`human-in-the-loop`) kaydedip modelin kalibrasyonunu düzenli güncellerdim.
