# Görev 1 – Veri analizi ve olasılık

## Kullanılan veri seti: 8-9

| Veri | Sayı |
|---|---:|
| Toplam e-posta | 400 |
| Gerçek spam | 80 |
| Spam olarak işaretlenen | 100 |
| Tespit edilemeyen gerçek spam | 20 |

## Sınıflandırma hesaplamaları

- Doğru pozitif (TP): 80 − 20 = 60
- Yanlış pozitif (FP): 100 − 60 = 40
- Yanlış negatif (FN): 20
- Gerçek normal e-posta: 400 − 80 = 320
- Doğru negatif (TN): 320 − 40 = 280

## Sınıflandırma tablosu

| Gerçek durum | Spam tahmini | Normal tahmini | Toplam |
|---|---:|---:|---:|
| Spam | 60 | 20 | 80 |
| Normal | 40 | 280 | 320 |
| Toplam | 100 | 300 | 400 |

## Olasılık hesaplamaları

1. Bir e-postanın gerçekten spam olma olasılığı: Gerçek spam / Toplam e-posta = 80 / 400 = 0,20 = **%20**.
2. Gerçek spamın tespit edilme olasılığı: TP / Gerçek spam = 60 / 80 = 0,75 = **%75**.
3. Spam olarak işaretlenen e-postanın gerçekten spam olma olasılığı: TP / Spam tahmini = 60 / 100 = 0,60 = **%60**.
4. Normal e-postanın yanlışlıkla spam olarak işaretlenme olasılığı: FP / Gerçek normal = 40 / 320 = 0,125 = **%12,5**.

## Genel değerlendirme

Doğru sınıflandırılan e-posta sayısı: 60 + 280 = 340.

Yanlış sınıflandırılan e-posta sayısı: 40 + 20 = 60.

Doğruluk oranı: 340 / 400 × 100 = %85.

Hata oranı: 60 / 400 × 100 = %15.

Sistem 20 gerçek spamı tespit edememiş ve 40 normal e-postayı yanlışlıkla spam olarak işaretlemiştir.
