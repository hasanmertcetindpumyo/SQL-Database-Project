# Üyelik Paketleri Tablosu

## 1. Tablo Hakkında

Üyelik Paketleri tablosu, spor salonunda müşterilere sunulan üyelik seçeneklerini ve bu seçeneklerin ücret bilgilerini saklamak için oluşturulmuştur.

Her üyelik paketine özel bir numara atanır.

## 2. Tablo Alanları

|Alan Adı|Veri Türü|Açıklama|
|---|---|---|
|PaketID|INT|Paket numarası|
|PaketAdi|VARCHAR(50)|Üyelik paketinin adı|
|Sure|INT|Paket süresi (ay)|
|Ucret|DECIMAL(10,2)|Paket ücreti|

## 3. Anahtarlar

**Primary Key (PK):**

PaketID alanı tablonun birincil anahtarıdır. Her üyelik paketinin benzersiz bir numarası olmasını sağlar.

**Foreign Key (FK):**

Bu tabloda başka bir tabloya bağlanan Foreign Key bulunmamaktadır.

Uyeler tablosundaki PaketID alanı bu tablodaki PaketID alanına referans verir.

## 4. Örnek SQL Sorgusu

```
SELECT * FROM UyelikPaketleri;
```

Bu sorgu, spor salonunda bulunan bütün üyelik paketlerini görüntüler.

## 5. Örnek Üyelik Paketleri

|PaketID|PaketAdi|Sure|Ucret|
|---|---|---|---|
|1|Aylik|1|1000.00|
|2|3 Aylik|3|2700.00|
|3|Yillik|12|9000.00|

## 6. İlgili Konular

- [[Spor-Salonu-Veritabani-Tasarimi]]
    
- [[Uyeler-Tablosu]]
    
- [[Antrenorler-Tablosu]]
    
- [[Iliskisel-Veritabani]]
    
- [[SELECT]]
    

## Etiketler

#uygulama #veritabani #spor-salonu #sql