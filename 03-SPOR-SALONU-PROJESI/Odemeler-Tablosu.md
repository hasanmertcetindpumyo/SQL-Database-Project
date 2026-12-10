# Ödemeler Tablosu

## 1. Tablo Hakkında

Ödemeler tablosu, spor salonuna kayıtlı üyelerin gerçekleştirdiği ödeme işlemlerini saklamak için oluşturulmuştur.

Her ödeme işlemine özel bir numara atanır. Böylece üyelerin ödeme geçmişi takip edilebilir.

## 2. Tablo Alanları

|Alan Adı|Veri Türü|Açıklama|
|---|---|---|
|OdemeID|INT|Ödeme numarası|
|UyeID|INT|Üye numarası|
|OdemeTarihi|DATE|Ödeme tarihi|
|Tutar|DECIMAL(10,2)|Ödeme tutarı|
|OdemeDurumu|VARCHAR(30)|Ödeme durumu|

## 3. Anahtarlar

**Primary Key (PK):**

OdemeID alanı tablonun birincil anahtarıdır. Her ödeme işleminin benzersiz bir numarası olmasını sağlar.

**Foreign Key (FK):**

UyeID alanı, Uyeler tablosundaki UyeID alanına referans verir.

Bu bağlantı sayesinde hangi üyenin hangi ödemeyi yaptığı takip edilebilir.

## 4. Örnek SQL Sorgusu

```
SELECT * FROM Odemeler;
```

Bu sorgu ödeme tablosundaki bütün kayıtları görüntüler.

## 5. Örnek Ödeme Kayıtları

|OdemeID|UyeID|OdemeTarihi|Tutar|OdemeDurumu|
|---|---|---|---|---|
|1|1|2026-12-01|1000.00|Odendi|
|2|2|2026-12-03|2700.00|Odendi|
|3|3|2026-12-05|9000.00|Bekliyor|

## 6. İlgili Konular

- [[Spor-Salonu-Veritabani-Tasarimi]]
    
- [[Uyeler-Tablosu]]
    
- [[UyelikPaketleri-Tablosu]]
    
- [[Antrenorler-Tablosu]]
    
- [[SELECT]]
    
- [[WHERE]]
    

## Etiketler

#uygulama #veritabani #spor-salonu #sql