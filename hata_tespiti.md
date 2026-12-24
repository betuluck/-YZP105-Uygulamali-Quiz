# Görev 2 – Yapay Zekânın Hatalarını Bulma

**Veri seti: 8-9**

## 1. Tüm e-postalar doğru sınıflandırılmıştır.

**Yanlış.** Sistem bazı e-postaları hatalı sınıflandırmıştır.

- Doğru: 60 + 280 = 340
- Yanlış: 40 + 20 = 60
- Doğruluk: 340 / 400 × 100 = %85
- Hata: 60 / 400 × 100 = %15

**Düzeltilmiş ifade:** 400 e-postanın 340 tanesi doğru, 60 tanesi yanlış sınıflandırılmıştır.

## 2. Gerçek spamların tespit edilme olasılığı ile spam tahmininin doğru olma olasılığı her zaman aynıdır.

**Yanlış.** Bu iki olasılığın paydaları farklıdır.

- Recall: 60 / 80 × 100 = %75
- Precision: 60 / 100 × 100 = %60
- Fark: 15 yüzde puanı.

**Düzeltilmiş ifade:** Bu iki olasılık her zaman aynı değildir.

## 3. %95 güven skoru varsa yanlış karar verme ihtimali bulunmaz.

**Yanlış.** Güven skoru tahminin doğruluğunu garanti etmez. İyi kalibre edilmiş bir modelde %95 güven yaklaşık %5 hata olasılığına karşılık gelebilir. Veri setinde güven skorları bulunmadığı için bu iddia doğrudan sayısal olarak doğrulanamaz.

**Düzeltilmiş ifade:** Yüksek güven skoruna rağmen model yanlış karar verebilir.

## 4. Normal e-postanın yanlışlıkla spam klasörüne gönderilmesi önemsizdir.

**Yanlış.** Önemli üniversite duyuruları, sınav bilgileri ve akademik yazışmalar gözden kaçabilir.

- Gerçek normal e-posta: 400 − 80 = 320
- Yanlış spam tahmini: 100 − 60 = 40
- Yanlış pozitif oranı: 40 / 320 × 100 = %12,5

**Düzeltilmiş ifade:** Normal e-postaların yanlışlıkla spam olarak işaretlenmesi önemli bir hatadır ve azaltılmalıdır.

## 5. Yapay zekâ sistemlerinde insan kontrolüne ihtiyaç yoktur.

**Yanlış.** Sistem hata yapabilir. Özellikle belirsiz ve önemli e-postalarda insan kontrolü faydalıdır.

- Toplam hata: 40 + 20 = 60
- Hata oranı: 60 / 400 × 100 = %15

**Düzeltilmiş ifade:** Özellikle belirsiz ve kritik kararlar için insan kontrolüne ihtiyaç vardır.

## Genel değerlendirme

Beş ifade de yanlıştır. Yapay zekâ çıktıları mevcut verilerle karşılaştırılmalı ve gerektiğinde insan denetimine başvurulmalıdır.
