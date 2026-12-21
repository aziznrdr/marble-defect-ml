# marble-defect-ml

Mermer yüzey kusurlarını sınıflandıran model eğitimi (MobileNetV3Large, transfer learning).
Bu model [MarbleDefect](https://github.com/aziznrdr/MarbleDefect) Android uygulamasında kullanılır.

## Sınıflar
catlak, leke, oyuk, saglam

## Veri seti
Roboflow Universe, "Stone-Classification" (astonetech), lisans CC BY 4.0.
Etiketler `_classes.csv` dosyasından 4 sınıfa eşlendi:
- cracked marble, Cranite cracked -> catlak
- black spots -> leke
- Pit -> oyuk
- no-defect-granite, no-defect-marble -> saglam

Veri Git'e eklenmedi (`data/` klasörü `.gitignore` içinde).

## Yöntem
- %70 / %15 / %15 train/val/test bölmesi
- Augmentation: çevirme, döndürme, zoom, parlaklık, kontrast
- İki aşamalı eğitim: önce üst katman, sonra ince ayar
- TFLite dışa aktarma (224x224 RGB, float32, 0-255)

## Sonuçlar
Test seti: 28 görsel. **Test doğruluğu: 0.75**

| Sınıf | Precision | Recall | F1 | Test görsel sayısı |
|---|---|---|---|---|
| catlak | 0.83 | 0.83 | 0.83 | 6 |
| leke | 0.50 | 0.50 | 0.50 | 4 |
| oyuk | 0.60 | 0.75 | 0.67 | 4 |
| saglam | 0.85 | 0.79 | 0.81 | 14 |
| macro avg | 0.69 | 0.72 | 0.70 | 28 |

Grafikler: `results/confusion_matrix.png`, `results/training_curves.png`
Ayrıntılı rapor: `results/classification_report.txt`

## Sınırlılıklar
- Test seti çok küçük (28 görsel, bazı sınıflarda 4). Bu yüzden yukarıdaki oranlar kesin değil, tek bir görsel sonucu belirgin değiştirir.
- Leke sınıfı en zayıf (F1 0.50), oyuk ve leke az örnekle öğrenildi.
- Veri setinde granit ve diğer taşlar da var, model sadece mermere özel değil.
- Doğal mermer damarları ile çatlak karışabiliyor, güven düşüyor.
- Modelde "bilinmiyor" sınıfı yok, mermer olmayan görsele de bir sınıf verir.
- Gelecek iş: daha fazla ve daha dengeli veri, gerçek mermer atölyesi fotoğrafları.