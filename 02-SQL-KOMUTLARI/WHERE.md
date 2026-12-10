# WHERE Komutu

## Tanım

WHERE, SQL sorgularında belirli koşulları sağlayan kayıtları seçmek için kullanılan komuttur.

Veriler üzerinde filtreleme yapılmasını sağlar.

## Kullanım Şekli

```
SELECT sütun_adi
FROM tablo_adi
WHERE koşul;
```

## Örnek 1: Belirli bir üyeyi bulma

```
SELECT * FROM Uyeler
WHERE UyeID = 1;
```

Bu sorgu, üye numarası 1 olan kaydı getirir.

## Örnek 2: Belirli üyelik paketini bulma

```
SELECT * FROM Uyeler
WHERE PaketTuru = 'Aylik';
```

Bu sorgu, üyelik paketi Aylik olan üyeleri listeler.

## Karşılaştırma Operatörleri

- `=` : Eşittir.
    
- `>` : Büyüktür.
    
- `<` : Küçüktür.
    
- `>=` : Büyük veya eşittir.
    
- `<=` : Küçük veya eşittir.
    
- `<>` : Eşit değildir.
    

## İlgili Konular

- [[SQL-Komutlari]]
    
- [[SELECT]]
    
- [[INSERT]]
    

## Etiketler

#sql #temel #filtreleme