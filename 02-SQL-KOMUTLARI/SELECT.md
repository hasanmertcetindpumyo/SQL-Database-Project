# SELECT Komutu

## Tanım

SELECT, ilişkisel veritabanlarında tablolarda bulunan verileri görüntülemek ve sorgulamak için kullanılan SQL komutudur.

Belirli sütunlar veya tablodaki bütün sütunlar seçilebilir.

## Kullanım Şekli

```
SELECT sütun_adi FROM tablo_adi;
```

Bütün sütunları görüntülemek için yıldız (*) işareti kullanılır.

## Örnek 1: Bütün üyeleri listeleme

```
SELECT * FROM Uyeler;
```

Bu sorgu Uyeler tablosundaki bütün kayıtları listeler.

## Örnek 2: Belirli sütunları listeleme

```
SELECT AdSoyad, PaketTuru
FROM Uyeler;
```

Bu sorgu yalnızca üyelerin adlarını ve üyelik paketlerini görüntüler.

## İlgili Konular

- [[SQL-Komutlari]]
    
- [[WHERE]]
    
- [[Veritabani-Nedir]]
    

## Etiketler

#sql #temel #sorgulama