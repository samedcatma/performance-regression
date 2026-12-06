# 📊 Vücut Yağ Oranı ve Ağırlık Tahmini: Regresyon Analizi (R)

## 📌 Proje Özeti
Bu çalışma, 436 katılımcının vücut ölçümlerini içeren veri seti üzerinde R kullanarak uçtan uca veri ön işleme, basit ve çoklu doğrusal regresyon modellemesi ile varsayım testlerini kapsamaktadır.

## 📈 Veri Seti & Değişkenler
* **Gözlem Sayısı:** 436 Gözlem (252 Erkek, 184 Kadın — %80 Eğitim, %20 Test)
* **Hedef Değişkenler:**
  * `Weight` : Basit doğrusal regresyon modeli hedef değişkeni
  * `BodyFat` : Çoklu doğrusal regresyon modeli hedef değişkeni (Vücut yağ oranı)
* **Öne Çıkan Bağımsız Değişkenler:**
  * `Neck`, `Chest`, `Abdomen`, `Biceps`, `Hip`, `Forearm`, `Wrist`, `Age`, `Height`

## 🛠️ Uygulanan Yöntemler ve Adımlar
* **Kayıp Veri Yönetimi:** `mice` paketi ile 17 adet kayıp gözlem (NA) için çoklu atama (imputation) uygulandı.
* **Aykırı Değer Temizliği:** Mahalanobis uzaklığı ve Ki-Kare (%95 güven düzeyi) eşik değeri ile 18 aykırı gözlem tespit edilip çıkarıldı.
* **Basit Doğrusal Regresyon:** `Neck` ile `Weight` tahmini yapıldı; aykırı değer temizliği sonrası modelin AIC, BIC, MSE, RMSE, MAE ve MAPE skorlarında belirgin iyileşme sağlandı.
* **Çoklu Doğrusal Regresyon & Model Seçimi:** Çift yönlü Stepwise (Aşamalı) regresyon ile açıklayıcılık oranı ($R^2$) %13'ten %53'e çıkarıldı ve AIC 2350'den 2142'ye düşürüldü.
* **Varsayım Kontrolleri:**
  * **Çoklu Doğrusallık:** `car::vif()` ile VIF değerleri incelendi ve `Weight` değişkeni modelden çıkarılarak model güncellendi.
  * **Değişen Varyans:** Breusch-Pagan testi (`lmtest::bptest`) uygulandı.
  * **Normallik:** Q-Q Plot, histogram ve büyük örneklem ($N > 300$) için Lilliefors testi (`nortest::lillie.test`) kullanıldı.

## 📦 Kullanılan R Paketleri
`readr` • `dplyr` • `ggplot2` • `broom` • `ggpubr` • `PerformanceAnalytics` • `mice` • `caret` • `car` • `lmtest` • `nortest`
```[cite: 4]
