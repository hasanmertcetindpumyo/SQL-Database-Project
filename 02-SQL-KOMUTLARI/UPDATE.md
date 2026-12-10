# UPDATE Komutu

## Tanım

UPDATE, veritabanında bulunan mevcut kayıtları değiştirmek ve güncellemek için kullanılan SQL komutudur.

## Kullanım Şekli

```
UPDATE tablo_adi
SET sutun_adi = yeni_deger
WHERE kosul;
```

## Örnek 1: Üyelik paketini güncelleme

```
UPDATE Uyeler
SET PaketTuru = 'Yillik'
WHERE UyeID = 1;
```

Bu sorgu, üye numarası 1 olan kişinin üyelik paketini yıllık olarak değiştirir.

## Örnek 2: Üye bilgilerini güncelleme

```
UPDATE Uyeler
SET AdSoyad = 'Mehmet Kaya'
WHERE UyeID = 2;
```

Bu sorgu, üye numarası 2 olan kişinin adını günceller.

## Dikkat Edilmesi Gerekenler

- UPDATE komutu mevcut kayıtları değiştirir.
    
- SET bölümü hangi bilginin değiştirileceğini belirtir.
    
- WHERE belirli bir kaydı seçer.
    
- WHERE kullanılmazsa tablodaki bütün kayıtlar güncellenebilir.
    

## İlgili Konular

- [[SQL-Komutlari]]
    
- [[SELECT]]
    
- [[WHERE]]
    
- [[INSERT]]
    
- [[DELETE]]
    

## Etiketler

#sql #temel #veri-guncelleme