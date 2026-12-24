# Görev 3 – Karar Mekanizması Tasarlama (20 Puan)

**Veri seti aralığı:** 8-9

## 1. Karar mekanizmaları

Spam skoru yükseldikçe sistemin e-postayı spam olarak değerlendirme eğilimi artar. Belirsiz durumlarda e-posta insan kontrolüne gönderilir.

| Karar | Sistem 1: Daha fazla spam engelleme | Sistem 2: Normal mesajları koruma |
|---|---|---|
| Spam | %60 ve üzeri | %90 ve üzeri |
| İnsan kontrolü | %30 dahil, %60 hariç | %50 dahil, %90 hariç |
| Normal | %30 altı | %50 altı |

Sistem 1 daha düşük spam eşiği kullanarak daha fazla şüpheli mesajı engeller. Sistem 2 ise spam eşiğini yükselterek normal mesajların yanlışlıkla engellenmesi riskini azaltmayı amaçlar. Bu eşikler benim tasarım tercihimdir; ölçülmüş optimum eşikler değildir.

## 2. E-postaların karşılaştırılması

| E-posta | Spam skoru | Sistem 1 | Sistem 2 |
|---|---:|---|---|
| A | %98 | Spam | Spam |
| B | %85 | Spam | İnsan kontrolü |
| C | %67 | Spam | İnsan kontrolü |
| D | %52 | İnsan kontrolü | İnsan kontrolü |
| E | %29 | Normal | Normal |
| F | %8 | Normal | Normal |

## 3. Kararların özeti

| Karar | Sistem 1 | Sistem 2 |
|---|---:|---:|
| Spam | 3 | 1 |
| İnsan kontrolü | 1 | 3 |
| Normal | 2 | 2 |
| Toplam | 6 | 6 |

Sistem 1 daha fazla mesajı doğrudan spam olarak işaretler. Sistem 2 ise B ve C mesajlarını doğrudan engellemek yerine insan kontrolüne gönderir. Bunun karşılığında insan denetimi için daha fazla zaman gerekir.

## 4. Sistem tercihim ve gerekçesi

Sistem 2'yi tercih ederim. Üniversitede sınav duyuruları, ders bilgileri ve akademik yazışmaların yanlışlıkla spam klasörüne gönderilmesi önemli sorunlara yol açabilir.

Görev 1'de kullandığım 8-9 veri setinde 320 normal e-postanın 40 tanesi yanlışlıkla spam olarak işaretlenmiştir. Bu oran 40 / 320 × 100 = %12,5'tir. Bu nedenle normal mesajların korunmasına öncelik veren ve şüpheli mesajları insan kontrolüne gönderen bir mekanizmayı tercih ederim.

Sistem 2'nin dezavantajı, daha fazla insan kontrolü gerektirmesi ve bazı spam mesajların normal kabul edilebilmesi riskidir. Altı e-postanın gerçek sınıfları verilmediği için iki sistemin gerçek doğruluk veya hata oranları hesaplanamaz. Önerilen eşiklerin başarısı etiketlenmiş verilerle test edilmelidir.
