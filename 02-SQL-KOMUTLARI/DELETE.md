# DELETE Komutu

## Tanım

DELETE, veritabanındaki tablolardan istenilen kayıtları silmek için kullanılan SQL komutudur.

## Kullanım Şekli

```
DELETE FROM tablo_adi
WHERE kosul;
```

## Örnek 1: Belirli bir üyeyi silme

```
DELETE FROM Uyeler
WHERE UyeID = 1;
```

Bu komut, üye numarası 1 olan kaydı tablodan siler.

## Örnek 2: Belirli üyelik paketine sahip kayıtları silme

```
DELETE FROM Uyeler
WHERE PaketTuru = 'Deneme';
```

Bu komut, üyelik paketi Deneme olan kayıtları siler.

## Dikkat Edilmesi Gerekenler

- DELETE komutu tablodaki kayıtları siler.
    
- WHERE belirli kayıtların silinmesini sağlar.
    
- WHERE kullanılmazsa tablodaki bütün kayıtlar silinebilir.
    
- Silme işlemi öncesinde doğru kayıtların seçildiğinden emin olunmalıdır.
    
## İlgili Konular

- [[SQL-Komutlari]]
    
- [[SELECT]]
    
- [[WHERE]]
    
- [[INSERT]]
    
- [[UPDATE]]
    

## Etiketler

#sql #temel #veri-silme