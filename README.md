# Rice Leaf Disease Classification — YAZ20411 Derin Öğrenme

DATASET-3 (Rice Leaf Disease): Bacterialblight, Blast, Brownspot, Tungro.

## İçerik

| Dosya | Açıklama |
|---|---|
| `Rice_Leaf_Disease_Colab.ipynb` | Projenin tamamı: veri bölme, kendi CNN, Optuna + Random Search, 4 transfer modeli, test metrikleri, Gradio uygulaması. Colab'da (T4 GPU) baştan sona çalıştırılmıştır; tüm çıktılar hücrelerin altındadır. |
| `Pirinc_Yapragi_Uygulama.html` | Kullanıcı uygulaması: çift tıklayınca tarayıcıda açılır, kurulum ve internet gerektirmez. Final CNN ağırlıkları dosyanın içine gömülüdür, tahmin TensorFlow.js ile tarayıcıda yapılır. |
| `model/final_cnn.weights.h5` | Notebook'ta eğitilen final CNN ağırlıkları. |
| `model/en_iyi_ayar.json` | Optuna'nın bulduğu en iyi hiperparametreler. |

## Uygulamayı çalıştırma

`Pirinc_Yapragi_Uygulama.html` dosyasına çift tıklayın, bir yaprak fotoğrafı seçin; model dört sınıfın olasılığını gösterir.

## Notebook'u çalıştırma

Colab'da açıp T4 GPU seçin. Veri seti `MyDrive/derin/` altında dört sınıf klasörü olarak bulunmalıdır. Çalışma zamanı → Tümünü çalıştır.
