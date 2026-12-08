# Otomotiv Satış, Müşteri Tercihleri ve Talep Planlama Analizi

## Projenin Amacı ve İş Problemi

Bu projede, otomotiv sektöründeki satış verileri kullanılarak marka ve model bazında satış performansının, müşteri tercihlerinin ve yıllara göre pazar eğilimlerinin analiz edilmesi amaçlanmıştır.

Çalışma kapsamında eksik veriler kontrol edilmiş; marka, model, kasa tipi, renk, yakıt türü, fiyat ve donanım özellikleri satış adetleri ve müşteri değerlendirme puanları açısından incelenmiştir.

SQL analizleri ve Power BI görselleştirmeleriyle satış performansının farklı boyutlarda değerlendirilmesi hedeflenmiştir.

## Kullanılan Araçlar ve Yöntemler

- **Veritabanı:** Microsoft SQL Server
- **Veri Görselleştirme:** Microsoft Power BI
- **Uygulanan SQL Teknikleri:**
  - Veri kalitesi kontrolleri ve eksik değerlerin tespiti
  - `GROUP BY` ve `ORDER BY` ile gruplama ve sıralama
  - `SUM`, `AVG` ve `ROUND` ile toplulaştırma ve hesaplamalar
  - `TRY_CAST` ile veri tipi dönüşümü
  - `LEFT` ile metin alanlarından veri çıkarımı
  - `TOP` ile ilk sıralardaki sonuçların belirlenmesi

## Analiz Başlıkları ve Kapsam

1. **Veri Hazırlığı ve Kalite Kontrolü:** Eksik değer içeren kayıtların tespit edilmesi.
2. **Satış Performansı Analizi:** Marka ve model bazında satış tutarlarının ve satış adetlerinin karşılaştırılması.
3. **Müşteri Tercihleri:** Kasa tipi ve renk seçeneklerine göre satış adetlerinin incelenmesi.
4. **Yakıt Tüketimi ve Satış Analizi:** Yakıt türü ve MPG değerlerine göre satış tutarlarının ve satış adetlerinin karşılaştırılması.
5. **Fiyat ve Müşteri Memnuniyeti Analizi:** Model bazında ortalama araç fiyatı, toplam satış tutarı ve müşteri değerlendirme puanlarının incelenmesi.
6. **Güvenlik ve Donanım Özellikleri:** Güvenlik ve eğlence donanımlarına göre satış tutarlarının ve müşteri değerlendirme puanlarının karşılaştırılması.
7. **Piyasa Eğilimi (Trend) Analizi:** Yıllara göre marka, model, kasa tipi ve yakıt türü bazında satış adetlerinin incelenmesi.

## Power BI Dashboard

SQL analizlerini görselleştirmek ve otomotiv satış performansını farklı boyutlarda incelemek amacıyla Microsoft Power BI kullanılarak etkileşimli bir dashboard hazırlanmıştır.

Dashboard üzerinden satış adetleri, marka ve model performansı, yakıt türü ve kasa tipi dağılımları görsel olarak incelenebilmektedir.

**Dashboard Projesi:** [2023 Car Sales Power BI Dashboard](https://github.com/Melisazd/2023-Car-Sales-PowerBI-Dashboard)

**Dashboard Görseli:**

![Otomotiv Satış Analizi Dashboard](https://github.com/Melisazd/2023-Car-Sales-PowerBI-Dashboard/blob/main/dashboard.png)

## Proje Kazanımları

- SQL kullanarak satış verilerini sorgulama ve analiz etme
- Veri kalitesi kontrolleri gerçekleştirme
- Marka, model ve ürün özelliklerine göre satış performansını karşılaştırma
- Toplulaştırma fonksiyonlarıyla iş göstergeleri oluşturma
- Power BI ile analiz sonuçlarını görselleştirme
- Verileri yönetici raporu formatında sunma
