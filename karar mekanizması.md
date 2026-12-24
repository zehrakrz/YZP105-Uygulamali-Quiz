# Görev 3 – Karar Mekanizması Tasarlama

* **Kullanılan Veri Seti Aralığı:** `0-2`
* **Verilen Güven Skorları:** A: `%98`, B: `%85`, C: `%67`, D: `%52`, E: `%29`, F: `%8`

## 1. Karar Aralıkları

| Sistem | Spam | İnsan Kontrolü | Normal E-Posta | Tasarım Amacı |
| :--- | :---: | :---: | :---: | :--- |
| **Sistem 1 (Spam engelleme öncelikli)** | `>= %60` | `%30 – %59` | `< %30` | Daha fazla spamı engellemek; belirsizleri erken incelemeye almak |
| **Sistem 2 (Yanlış pozitif azaltma öncelikli)** | `>= %85` | `%45 – %84` | `< %45` | Normal e-postaların yanlışlıkla spam klasörüne düşmesini en aza indirmek |

## 2. E-Posta Bazlı Karşılaştırma Tablosu

| E-Posta | Spam Skoru | Sistem 1 Sonucu | Sistem 2 Sonucu | Kısa Not |
| :---: | :---: | :--- | :--- | :--- |
| **A** | `%98` | Spam | Spam | İki sistemde de doğrudan spam |
| **B** | `%85` | Spam | Spam | İki sistemde de spam eşiğinde |
| **C** | `%67` | Spam | İnsan Kontrolü | Sistem 1 engeller, Sistem 2 incelemeye bırakır |
| **D** | `%52` | İnsan Kontrolü | İnsan Kontrolü | İki sistemde de insan incelemesi |
| **E** | `%29` | Normal | İnsan Kontrolü | Sistem 1 gelen kutusuna alır, Sistem 2 kontrol ister |
| **F** | `%8` | Normal | Normal | İki sistemde de doğrudan normal |

## 3. Tercih ve Gerekçe

**Tercihim: Sistem 2.**

* **Neden:** Üniversite ortamında kaçırılan bir sınav duyurusu, başvuru/kayıt bildirimi veya resmi e-postanın maliyeti, gelen kutusuna düşen bir spam e-postaya kıyasla çok daha yüksektir.
* `0-2` veri setinde zaten `16` normal e-postanın (`%10` FPR) yanlışlıkla spam olarak işaretlenmiş olması, yanlış pozitifleri azaltan ve kritik vakaları (ör. `C` ve `E`) insan kontrolüne yönlendiren yaklaşımı daha güvenli kılar.
