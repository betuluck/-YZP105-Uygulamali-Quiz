# YZP105 – Uygulamalı Quiz

## Akıllı E-Posta Filtreleme ve Karar Analizi

**Ders:** YZP105 – Yapay Zekâya Giriş  
**Üniversite:** Bartın Üniversitesi – Bartın Meslek Yüksekokulu  
**Kullanılan veri seti:** 8-9

## Projenin amacı

Bu çalışmanın amacı, üniversiteye gelen e-postaları spam ve normal olarak sınıflandıran bir yapay zekâ sisteminin performansını incelemek, hatalarını belirlemek ve daha güvenilir karar mekanizmaları tasarlamaktır.

## Kullanılan veri seti

| Veri | Sayı |
|---|---:|
| Toplam e-posta | 400 |
| Gerçek spam | 80 |
| Spam olarak işaretlenen | 100 |
| Tespit edilemeyen gerçek spam | 20 |

## Proje dosyaları

| Dosya | Açıklama | Puan |
|---|---|---:|
| [veri_analizi.md](veri_analizi.md) | Sınıflandırma tablosu ve olasılık hesaplamaları | 25 |
| [hata_tespiti.md](hata_tespiti.md) | Yapay zekâ ifadelerinin değerlendirilmesi | 20 |
| [karar_mekanizmasi.md](karar_mekanizmasi.md) | İki karar sisteminin tasarımı ve karşılaştırılması | 20 |
| [prompt_deneyleri.md](prompt_deneyleri.md) | Prompt tasarımı, deneyler ve karşılaştırma | 25 |
| [bireysel_degerlendirme.md](bireysel_degerlendirme.md) | Bireysel değerlendirme ve geliştirme önerileri | 10 |

## Temel sonuçlar

- Doğru tespit edilen spam: 60
- Yanlışlıkla spam olarak işaretlenen normal e-posta: 40
- Tespit edilemeyen spam: 20
- Doğru sınıflandırılan normal e-posta: 280
- Genel doğruluk oranı: %85
- Genel hata oranı: %15
- Gerçek spam tespit oranı: %75
- Spam tahmininin doğruluk oranı: %60
- Normal e-postaların yanlışlıkla spam olarak işaretlenme oranı: %12,5

## Yöntem ve değerlendirme

Çalışmada sınıflandırma sonuçları, koşullu olasılık hesaplamaları, hata analizi, güven skoruna dayalı karar aralıkları ve prompt tasarımı ele alınmıştır. Özellikle normal e-postaların yanlışlıkla engellenmesini azaltmak ve belirsiz durumlarda insan kontrolünden yararlanmak hedeflenmiştir.

## Çalışmanın durumu

Prompt deneyi dosyasındaki örnek yanıtların teslim öncesinde gerçek deney yanıtlarıyla değiştirilmesi ve karşılaştırmanın bu yanıtlara göre doğrulanması gerekmektedir. Karar eşikleri önerilen tasarım değerleridir; deneysel olarak doğrulanmış değildir.
