# 📝 Otonom Araçlar Üzerine Metin Madenciliği (Text Analytics)

## 📌 Proje Özeti
Bu çalışma, *Avrupa Bilim ve Teknoloji Dergisi* (Özel Sayı, S. 181-186, Kasım 2020) kapsamında yayımlanan **"Otonom Araçların Otomotiv Sektörüne Etkileri ve Beraberinde Getirdiği Yenilikler"** başlıklı akademik makale üzerinde Python ile gerçekleştirilen metin madenciliği ve ön işleme adımlarını içermektedir.

* **Kaynak Makale:** [DergiPark - Avrupa Bilim ve Teknoloji Dergisi](https://dergipark.org.tr/en/download/article-file/1378709)

## 📊 Veri Kaynağı & Kapsam
Analiz edilen metin, otonom araç ekosistemini 6 ana başlıkta ele almaktadır:
1. Giriş ve Dördüncü Sanayi Devrimi
2. Otonom Sürüş Seviyeleri (SAE Seviye 0–5)
3. Otonom Araçlarda Kullanılan Teknolojiler (Sensörler, Radar, LiDAR, V2X)
4. Otonom Araç Geliştiren Şirketler
5. Otonom Araçlardaki Zorluklar ve Etik/Yasal Standartlar
6. Sonuç ve Gelecekteki Akıllı Şehirler

## 🛠️ Uygulanan Metin Ön İşleme ve Analiz Adımları
* **Veri Yapılandırma:** Ham metnin satırlara bölünerek `pandas` DataFrame yapısına (`Otonom Araç Analizi`) dönüştürülmesi.
* **Metin Normalizasyonu:** Tüm kelimelerin küçük harfe çevrilmesi.
* **Temizleme:** Düzenli ifadeler (Regex) kullanılarak noktalama işaretlerinin ve gereksiz karakterlerin kaldırılması.
* **Metin Analizi:** Kelime frekans analizi ve görselleştirme adımları.
