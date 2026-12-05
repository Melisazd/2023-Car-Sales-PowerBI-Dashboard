# 2023-Car-Sales-PowerBI-Dashboard
# Araç Satış ve Pazarlama Analizi Dashboard'u (Power BI)

Bu projede, 2022 ve 2023 yıllarına ait araç satış verilerini analiz ederek marka, model, yakıt tipi ve kasa tiplerine göre satış performansını inceledim. Amacım ham veriyi temizleyerek karar vericilerin hızlıca aksiyon alabileceği, sade ve etkileşimli bir yönetici özeti oluşturmaktı.

## 📊 Temel İstatistikler ve İş Bulguları

* **Genel Satış Hacmi:** Toplam **21 farklı marka** ve **80 model** üzerinden **272.840 adet** araç satışı gerçekleşti ve ortalama araç fiyatı **34.640 $** olarak kaydedildi.
* **Yıllık Dağılım:** Toplam satışların yaklaşık **%99'u** (270.040 adet) 2022 yılında gerçekleşirken, 2023 yılı verileri toplam hacmin **%1'lik** kısmını oluşturuyor.
* **Kasa ve Yakıt Tercihleri:** Müşteri talebinin büyük çoğunluğu **SUV** kasa tipinde yoğunlaşırken, yakıt türünde **benzinli (Gasoline)** araçlar elektrikli ve hibrit modellere kıyasla açık ara pazar lideri konumunda.
* **Marka ve Model Liderliği:** Satış adetlerinde **Honda Fit** (14.400 adet), **Hyundai Venue** (13.800 adet) ve **Kia Soul** (13.200 adet) ilk üç sırayı paylaşıyor.

## 🛠️ Uygulanan Teknik Adımlar

* **Veri Temizleme ve Dönüştürme (Power Query):** Metin formatında gelen satış rakamları sayısal veri tipine dönüştürülerek toplama ve ortalama işlemlerine uygun hale getirildi.
* **DAX Hesaplamaları:** Veri setindeki benzersiz marka ve model sayılarını dinamik olarak takip edebilmek için `COUNTROWS` ve `DISTINCT` fonksiyonlarıyla özel ölçüler (Measures) oluşturuldu.
* **Veri Görselleştirme:** Farklı değişkenlerin satış ve fiyat üzerindeki etkisini göstermek için kart görselleri, halka grafikler, yatay/dikey çubuk grafikler ve birikimli alan grafikleri kullanıldı.

## 📁 Depo İçeriği

* `Car_Sales_Analysis.pbix`: Power BI proje dosyası
* `2023_Car_Dataset.csv`: Analizde kullanılan ham veri seti
* `dashboard_preview.png`: Raporun genel görünümü

