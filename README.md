# Rice Leaf Disease Classification — YAZ20411 Derin Öğrenme

DATASET-3 (Rice Leaf Disease): Bacterialblight, Blast, Brownspot, Tungro.

## İçerik

| Dosya | Açıklama |
|---|---|
| `Rice_Leaf_Disease_Colab.ipynb` | Projenin tamamı: veri bölme, kendi CNN, Optuna + Random Search, 4 transfer modeli, test metrikleri, Gradio uygulaması. Colab'da (T4 GPU) baştan sona çalıştırılmıştır; tüm çıktılar hücrelerin altındadır. |
| `Pirinc_Yapragi_Uygulama.html` | Kullanıcı uygulaması: çift tıklayınca tarayıcıda açılır, kurulum ve internet gerektirmez. Seçilen model (MobileNetV3Large) dosyanın içine gömülüdür, tahmin TensorFlow.js ile tarayıcıda yapılır. |
| `model/MobileNetV3Large.weights.h5` | Doğrulama sonuçlarına göre seçilen modelin (MobileNetV3Large) eğitilmiş ağırlıkları. |
| `Derin_Ogrenme_Donem_Odevi_Raporu.docx` | Proje raporu. |

## Uygulamayı çalıştırma

`Pirinc_Yapragi_Uygulama.html` dosyasına çift tıklayın, bir yaprak fotoğrafı seçin; model dört sınıfın olasılığını gösterir.

## Notebook'u çalıştırma

Colab'da açıp T4 GPU seçin. Veri seti `MyDrive/derin/` altında dört sınıf klasörü olarak bulunmalıdır. Çalışma zamanı → Tümünü çalıştır.
