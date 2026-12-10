# INSERT Komutu

## Tanım

INSERT, veritabanındaki tablolara yeni kayıt eklemek için kullanılan SQL komutudur.

## Kullanım Şekli

```
INSERT INTO tablo_adi (sutun1, sutun2)
VALUES (deger1, deger2);
```

## Örnek 1: Yeni üye ekleme

```
INSERT INTO Uyeler (AdSoyad, PaketTuru)
VALUES ('Ahmet Yılmaz', 'Aylik');
```

Bu komut Uyeler tablosuna yeni bir üye kaydı ekler.

## Örnek 2: Birden fazla kayıt ekleme

```
INSERT INTO Uyeler (AdSoyad, PaketTuru)
VALUES
('Mehmet Demir', 'Aylik'),
('Ayşe Kaya', 'Yillik');
```

Bu komut tabloya iki yeni üye ekler.

## Dikkat Edilmesi Gerekenler

- Metin değerleri tek tırnak içerisinde yazılır.
    
- Sütun sırası ile değerlerin sırası aynı olmalıdır.
    
- Eklenen veriler tablonun yapısına uygun olmalıdır.
    

## İlgili Konular

- [[SQL-Komutlari]]
    
- [[SELECT]]
    
- [[WHERE]]
    
- [[UPDATE]]
    

## Etiketler

#sql #temel #veri-ekleme