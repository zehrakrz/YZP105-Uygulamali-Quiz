
# Görev 1 – Veri Analizi ve Olasılık

* **Kullanılan Veri Seti Aralığı:** `0-2`
* *(Gizlilik gereği öğrenci numarasının tamamı paylaşılmamıştır.)*

## 1. Veri Seti Değerleri

| Parametre | Değer |
| :--- | :---: |
| Toplam e-posta sayısı | 200 |
| Gerçek spam e-posta sayısı | 40 |
| Spam olarak işaretlenen e-posta sayısı | 46 |
| Tespit edilemeyen gerçek spam sayısı (FN) | 10 |

## 2. Sınıflandırma Sayılarının Hesaplanması

* **Gerçek normal e-posta sayısı:**
  `200 - 40 = 160`

* **Doğru tespit edilen spam e-posta (TP):**
  `Gerçek spam - Tespit edilemeyen gerçek spam = 40 - 10 = 30`

* **Yanlışlıkla spam olarak işaretlenen normal e-posta (FP):**
  `Spam olarak işaretlenen - TP = 46 - 30 = 16`

* **Doğru sınıflandırılan normal e-posta (TN):**
  `Gerçek normal e-posta - FP = 160 - 16 = 144`

* **Sağlama:**
  `TP (30) + FP (16) + TN (144) + FN (10) = 200`

### Sınıflandırma Tablosu (Karışıklık Matrisi Özeti)

| Sınıflandırma Sonucu | Adet | Açıklama |
| :--- | :---: | :--- |
| Doğru Tespit Edilen Spam (TP) | **30** | Gerçekten spam olup sistemin spam olarak işaretlediği e-postalar |
| Tespit Edilemeyen Gerçek Spam (FN) | **10** | Gerçekten spam olup sistemin kaçırdığı (normal saydığı) e-postalar |
| Yanlışlıkla Spam İşaretlenen Normal (FP) | **16** | Normal olduğu hâlde spam klasörüne gönderilen e-postalar |
| Doğru Sınıflandırılan Normal (TN) | **144** | Normal olup doğru şekilde gelen kutusuna ulaşan e-postalar |
| **Toplam** | **200** | |

## 3. Olasılık Hesaplamaları

### a) Bir e-postanın gerçekten spam olma olasılığı
$$\frac{\text{Gerçek spam}}{\text{Toplam e-posta}} = \frac{40}{200} = 0{,}20 = \%20$$

### b) Gerçek bir spam e-postanın sistem tarafından tespit edilme olasılığı (Recall)
$$\frac{\text{TP}}{\text{Gerçek spam}} = \frac{30}{40} = 0{,}75 = \%75$$

### c) Spam olarak işaretlenen bir e-postanın gerçekten spam olma olasılığı (Precision)
$$\frac{\text{TP}}{\text{Spam olarak işaretlenen}} = \frac{30}{46} \approx 0{,}6522 = \%65{,}22$$

### d) Normal bir e-postanın yanlışlıkla spam olarak işaretlenme olasılığı (FPR)
$$\frac{\text{FP}}{\text{Gerçek normal e-posta}} = \frac{16}{160} = 0{,}10 = \%10$$

## 4. Kısa Özet
* Sistem **200** e-postanın **174**'ünü (`30 + 144`) doğru sınıflandırmıştır (**%87** doğruluk).
* Gerçek spam e-postaların **%75**'ini yakalarken, **%25**'ini (`10` e-posta) kaçırmıştır.
* Spam klasörüne attığı **46** e-postanın **16**'sı normaldir; yani her 10 normal e-postadan **1**'i yanlışlıkla spam olarak işaretlenmektedir.
