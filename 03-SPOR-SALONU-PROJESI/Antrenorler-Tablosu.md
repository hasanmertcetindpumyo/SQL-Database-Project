# Antrenörler Tablosu

## 1. Tablo Hakkında

Antrenörler tablosu, spor salonunda görev yapan antrenörlerin kişisel ve mesleki bilgilerini saklamak için oluşturulmuştur.

Her antrenöre özel bir numara atanır. Bu numara sayesinde antrenörler birbirinden ayırt edilir.

## 2. Tablo Alanları

|Alan Adı|Veri Türü|Açıklama|
|---|---|---|
|AntrenorID|INT|Antrenör numarası|
|AdSoyad|VARCHAR(100)|Antrenörün adı ve soyadı|
|UzmanlikAlani|VARCHAR(100)|Uzmanlık alanı|
|Telefon|VARCHAR(20)|Telefon numarası|

## 3. Anahtarlar

**Primary Key (PK):**

AntrenorID alanı tablonun birincil anahtarıdır. Her antrenöre özel bir kimlik numarası verilmesini sağlar.

**Foreign Key (FK):**

Bu tabloda başka bir tabloya bağlanan Foreign Key bulunmamaktadır.

Üyeler tablosundaki AntrenorID alanı bu tabloya referans verir.

## 4. Örnek SQL Sorgusu

```
SELECT * FROM Antrenorler;
```

Bu sorgu, spor salonunda görev yapan bütün antrenörleri görüntüler.

## 5. Örnek Antrenör Kayıtları

|AntrenorID|AdSoyad|UzmanlikAlani|
|---|---|---|
|1|Ahmet Demir|Fitness|
|2|Mehmet Kaya|Vücut Geliştirme|
|3|Ayşe Yılmaz|Pilates|

## 6. İlgili Konular

- [[Spor-Salonu-Veritabani-Tasarimi]]
    
- [[Uyeler-Tablosu]]
    
- [[Iliskisel-Veritabani]]
    
- [[DBMS-Nedir]]
    
- [[SELECT]]
    

## Etiketler

#uygulama #veritabani #spor-salonu #sql