# Akbank-Deep-Learning-CNN-Model

## Proje Hakkında
Bu proje, farklı kart türlerini sınıflandırmak için Convolutional Neural Network (CNN) kullanır. Amaç, görseller üzerinden kartları doğru şekilde tanımaktır.

## Veri Seti
- Kullanılan veri seti: Cards Image Dataset
- Sınıf sayısı: 53 (tüm kartlar)
- Görüntü boyutu: 224x224
- Normalizasyon: Görseller 0-1 aralığına ölçeklendi

## Model Mimarisi
- Girdi katmanı: 224x224x3
- Konvolüsyon katmanları: 3x Conv2D + MaxPooling2D
- Flatten
- Fully Connected katman: Dense
- Çıkış katmanı: Softmax aktivasyonlu 53 sınıf

## Eğitim
- Epoch sayısı: 25
- Batch size: 64
- Optimizer: Adam
- Loss function: Categorical Crossentropy
- Eğitim doğruluğu: ~%81

## Özellikler / Analiz
- Eigen-CAM ile modelin dikkat ettiği bölgeler görselleştirildi
- Model, kart üzerinde karakteristik işaretleri doğru şekilde vurguluyor

## Kullanım
1. Notebook’u açın: `card_classification.ipynb`
2. Modeli eğitmek için ilgili hücreleri çalıştırın

## Gereksinimler
- Python 3.11
- TensorFlow 2.15
- Keras 2.15
- OpenCV, NumPy, Matplotlib, scikit-learn