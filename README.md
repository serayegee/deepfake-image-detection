# 🧠 Deepfake (Sahte Görüntü) Tespiti Projesi

Bu projede, gerçek (Real) ve yapay zeka tarafından üretilmiş sahte (Fake) görüntüleri ayırt etmek amacıyla farklı derin öğrenme modelleri karşılaştırmalı olarak incelenmiştir.

## 🚀 Kullanılan Modeller

Projede 4 farklı model kullanılmıştır:

- Custom CNN (özel tasarlanmış konvolüsyonel sinir ağı)
- EfficientNetB0
- Swin Transformer
- ConvNeXt

Bu modeller hem performans hem de yorumlanabilirlik açısından analiz edilmiştir.

---

## 📊 Proje İçeriği

- Veri yükleme ve ön işleme (normalizasyon, resize)
- Train / Validation / Test ayrımı (%70 / %15 / %15)
- Model eğitimi ve karşılaştırması
- Performans metrikleri:
  - Accuracy
  - Precision
  - Recall
  - F1-Score
  - AUC
- ROC Curve ve Confusion Matrix analizleri
- Overfitting analizi (loss & accuracy grafikleri)
- Grad-CAM ile model açıklanabilirliği

---

## 🧪 Veri Seti

Proje CIFAKE veri seti ile çalışmaktadır.


