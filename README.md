# 🔄 Churn Classification System

## Proje Tanımı
Müşteri ayrılma (churn) tahminini temel ve ileri seviye
olmak üzere iki farklı yaklaşımla ele alan TensorFlow projesi.

## 📁 Dosya Yapısı
```
churn-classification/
│
├── basic/
│   └── tensorflow_churn_prediction.ipynb
├── advanced/
│   └── tensorflow_churn_classification_advanced.ipynb
└── README.md
```

## 🔄 Projeler Arası Fark
| | Basic | Advanced |
|---|---|---|
| Model | Basit Dense | Dropout ekli |
| Eğitim | 50 epoch | Early Stopping |
| Validation | Yok | %15 val seti |
| Accuracy | %81 | %77 |

## 🛠️ Kullanılan Teknolojiler
- **TensorFlow/Keras** → Sınıflandırma modeli
- **Dropout** → Overfitting engelleme
- **Early Stopping** → Gereksiz eğitimi önleme
- **NumPy** → Sentetik veri üretimi
- **Scikit-learn** → Train/Val/Test ayırma

## 📌 Sistem Akışı
1. NumPy ile sentetik müşteri verisi üretildi
2. Train/Validation/Test olarak ayrıldı
3. Dropout ile güçlendirilmiş model kuruldu
4. Early Stopping ile optimum noktada durduruldu
5. Yeni müşteri için churn tahmini yapıldı