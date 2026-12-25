# YSA Enerji Tahmin Quiz

## Projenin Amacı
Bu projede, bir akıllı ev sistemine ait ortam sıcaklığı, evde bulunan kişi sayısı, aktif elektronik cihaz sayısı ve ortalama cihaz kullanım süresi verilerinden yola çıkarak günlük enerji tüketimini (kWh) tahmin eden bir Yapay Sinir Ağı (YSA) regresyon modeli geliştirilmiştir.

## Veri Seti ve Ön İşleme
- 1000 satırlık sentetik veri seti (`enerji_veri_seti.csv`) oluşturulmuştur.
- Eksik veri bulunmamaktadır.
- Veriler %80 eğitim, %20 test olarak ayrılmış ve `StandardScaler` ile yalnızca eğitim verisine göre ölçeklendirilmiştir.

## Model Mimarisi
- **Giriş Katmanı:** 4 özellik
- **1. Gizli Katman:** 64 nöron, ReLU
- **2. Gizli Katman:** 32 nöron, ReLU
- **3. Gizli Katman:** 16 nöron, ReLU
- **Çıkış Katmanı:** 1 nöron, Linear
- **Toplam Parametre Sayısı:** 2.945

## Eğitim Ayarları ve Kayıp Fonksiyonları
Aynı veri bölümü ve aynı başlangıç ağırlıkları kullanılarak iki ayrı model eğitilmiştir:
- **Model 1:** Mean Squared Error (MSE)
- **Model 2:** Mean Absolute Error (MAE)
- **Ortak Hiperparametreler:** Optimizer = Adam (`lr=0.001`), Epoch = 20, Batch Size = 32, Validation Split = 0.20

## Model Karşılaştırma Sonuçları (Test Seti)

| Model | MSE | MAE | RMSE | R² Skoru |
| :--- | :---: | :---: | :---: | :---: |
| MSE Modeli | 5.9254 | 1.9556 | 2.4342 | 0.7623 |
| **MAE Modeli** | **3.1261** | **1.4280** | **1.7681** | **0.8746** |

**Karşılaştırma Yorumu:** Ortak test metrikleri incelendiğinde **MAE Modeli**, hem daha düşük hata değerlerine (MSE: 3.1261, MAE: 1.4280, RMSE: 1.7681) hem de daha yüksek açıklayıcılık oranına (R² = 0.8746) ulaştığı için daha başarılı bulunmuş ve `enerji_tahmin_modeli.keras` olarak kaydedilmiştir.

## Kaydedilen Model ile 3 Ev Senaryosu Tahminleri
- **Senaryo 1 (Ekonomik / 1 kişi, ideal sıcaklık):** 10.59 kWh
- **Senaryo 2 (Standart aile / 3 kişi, ılık hava):** 15.70 kWh
- **Senaryo 3 (Yoğun tüketim / 5 kişi, çok sıcak hava):** 33.61 kWh

## Performans Grafikleri
![Eğitim ve Doğrulama Kayıp Grafikleri](kayip_grafikleri.png)
![Gerçek ve Tahmin Karşılaştırması](gercek_vs_tahmin.png)

## Değerlendirme Soruları
Değerlendirme sorularının cevapları [`degerlendirme_sorulari.md`](degerlendirme_sorulari.md) dosyasında yer almaktadır.
