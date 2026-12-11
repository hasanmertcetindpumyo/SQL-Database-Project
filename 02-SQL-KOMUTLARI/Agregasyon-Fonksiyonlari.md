# SQL Toplama ve Hesaplama Fonksiyonları

## 1. Agregasyon Fonksiyonları Nedir?

Agregasyon fonksiyonları, bir tablodaki birden fazla kayıt üzerinde işlem yaparak tek bir sonuç döndüren SQL fonksiyonlarıdır.

Verileri saymak, toplamak ve ortalama hesaplamak için kullanılır.

## 2. COUNT() Fonksiyonu

Tablodaki kayıtların sayısını bulur.

```
SELECT COUNT(*) AS UyeSayisi
FROM Uyeler;
```

Bu sorgu spor salonundaki toplam üye sayısını gösterir.

## 3. SUM() Fonksiyonu

Belirtilen sütundaki sayısal değerleri toplar.

```
SELECT SUM(Tutar) AS ToplamOdeme
FROM Odemeler;
```

Bu sorgu ödeme tablosundaki toplam tutarı hesaplar.

## 4. AVG() Fonksiyonu

Sayısal değerlerin ortalamasını hesaplar.

```
SELECT AVG(Tutar) AS OrtalamaOdeme
FROM Odemeler;
```

## 5. MIN() ve MAX() Fonksiyonları

MIN() en küçük değeri, MAX() ise en büyük değeri getirir.

```
SELECT MIN(Ucret) AS EnDusukUcret,
       MAX(Ucret) AS EnYuksekUcret
FROM UyelikPaketleri;
```

## 6. GROUP BY Kullanımı

Kayıtları belirli bir alana göre gruplandırır.

```
SELECT PaketID, COUNT(*) AS UyeSayisi
FROM Uyeler
GROUP BY PaketID;
```

Bu sorgu her üyelik paketinde kaç üye bulunduğunu gösterir.

## 7. İlgili Notlar

- [[SELECT]]
    
- [[WHERE]]
    
- [[INSERT]]
    
- [[Uyeler-Tablosu]]
    
- [[UyelikPaketleri-Tablosu]]
    
- [[Odemeler-Tablosu]]
    

## Etiketler

#temel #sql #uygulama #veritabani