# Değerlendirme Soruları ve Cevapları

### 1. Bu problem neden bir regresyon problemidir?
Tahmin edilmeye çalışılan hedef değişken (günlük enerji tüketimi, kWh) belirli kategorilerden veya sınıflardan oluşmaz; sürekli bir sayısal değerdir (örneğin 15.70 kWh). Sürekli sayısal değer tahminine dayanan denetimli öğrenme problemleri regresyon problemidir.

### 2. MSE ve MAE kayıp fonksiyonları arasındaki fark nedir?
- **MSE (Mean Squared Error):** Gerçek değer ile tahmin arasındaki farkların karelerinin ortalamasını alır. Hatayı karesel olarak büyütür ve her noktada türevlenebilir.
- **MAE (Mean Absolute Error):** Hataların mutlak değerlerinin ortalamasını alır. Tüm hataları doğrusal olarak cezalandırır ve doğrudan hedef değişkenin birimi (kWh) cinsinden yorumlanabilir.

### 3. Hangi kayıp fonksiyonu büyük tahmin hatalarına karşı daha duyarlıdır?
**MSE** büyük tahmin hatalarına ve aykırı değerlere karşı daha duyarlıdır. Hatanın karesi alındığı için büyük sapmalar kayıp değerini katlanarak artırır.

### 4. Optimizer ve kayıp fonksiyonu arasındaki fark nedir?
- **Kayıp fonksiyonu (Loss Function):** Modelin tahminlerinin gerçek değerlerden ne kadar uzak olduğunu ölçer ("Hata ne kadar?").
- **Optimizer (örn. Adam):** Kayıp fonksiyonundan elde edilen gradyanları kullanarak hatayı azaltacak şekilde ağın ağırlıklarını ve bias değerlerini günceller ("Ağırlıklar nasıl değiştirilmeli?").

### 5. Modeli kaydetmenin ve yeniden yüklemenin avantajları nelerdir?
- **Zaman ve kaynak tasarrufu:** Model her kullanımda baştan eğitilmez, doğrudan tahmin alınır.
- **Taşınabilirlik:** Eğitilen model farklı cihazlara, web servislerine veya uygulamalara kolayca entegre edilir.
- **Tutarlılık:** Model ve ölçekleyici (`scaler.pkl`) birlikte yeniden yüklendiğinde aynı girdiler için tutarlı tahminler üretilir.
