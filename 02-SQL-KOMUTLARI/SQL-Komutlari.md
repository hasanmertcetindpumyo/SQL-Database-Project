# SQL Komutları

**SQL (Structured Query Language)**, ilişkisel veritabanlarında verileri oluşturmak, sorgulamak, güncellemek ve silmek için kullanılan bir sorgulama dilidir.

SQL komutları sayesinde veritabanındaki bilgiler düzenli şekilde yönetilebilir.

## 1. SELECT

Tablolardaki verileri görüntülemek için kullanılır.

```
SELECT * FROM Uyeler;
```

Bu komut Üyeler tablosundaki bütün kayıtları getirir.

[[SELECT]]

## 2. WHERE

Sorgulama sırasında belirli bir koşula uyan kayıtları seçmek için kullanılır.

```
SELECT * FROM Uyeler
WHERE UyeID = 1;
```

Bu sorgu, üye numarası 1 olan kaydı getirir.

[[WHERE]]

## 3. INSERT

Veritabanına yeni kayıt eklemek için kullanılır.

```
INSERT INTO Uyeler (AdSoyad, PaketTuru)
VALUES ('Ahmet Yılmaz', 'Aylik');
```

[[INSERT]]

## 4. UPDATE

Mevcut kayıtları güncellemek için kullanılır.

```
UPDATE Uyeler
SET PaketTuru = 'Yillik'
WHERE UyeID = 1;
```

[[UPDATE]]

## 5. DELETE

Belirli koşula uyan kayıtları silmek için kullanılır.

```
DELETE FROM Uyeler
WHERE UyeID = 1;
```

**Önemli:** WHERE koşulu kullanılmazsa tablodaki bütün kayıtlar silinebilir.

[[DELETE]]

## İlgili Kavramlar

- [[Veritabani-Nedir]]
    
- [[DBMS-Nedir]]
    
- [[Iliskisel-Veritabani]]
    

## Etiketler

#sql #temel #komutlar