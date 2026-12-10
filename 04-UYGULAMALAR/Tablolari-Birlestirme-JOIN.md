# SQL JOIN ile Tabloları Birleştirme

## 1. JOIN Nedir?

JOIN, SQL'de birden fazla tabloyu ortak alanları üzerinden birleştirmek için kullanılan komuttur.

Bu sayede farklı tablolarda bulunan ilişkili bilgilere birlikte ulaşabiliriz.

## 2. INNER JOIN Örneği

Üyelerin isimlerini ve bağlı oldukları antrenörlerin isimlerini görüntülemek için kullanılır.

```
SELECT
    Uyeler.AdSoyad AS UyeAdi,
    Antrenorler.AdSoyad AS AntrenorAdi
FROM Uyeler
INNER JOIN Antrenorler
ON Uyeler.AntrenorID = Antrenorler.AntrenorID;
```

Bu sorgu, üyeler ile antrenörleri AntrenorID alanı üzerinden birleştirir.

## 3. Birden Fazla Tabloyu Birleştirme

Üyelerin adını, antrenörünü ve üyelik paketini birlikte görüntüleyebiliriz.

```
SELECT
    Uyeler.AdSoyad AS UyeAdi,
    Antrenorler.AdSoyad AS AntrenorAdi,
    UyelikPaketleri.PaketAdi
FROM Uyeler
INNER JOIN Antrenorler
ON Uyeler.AntrenorID = Antrenorler.AntrenorID
INNER JOIN UyelikPaketleri
ON Uyeler.PaketID = UyelikPaketleri.PaketID;
```

## 4. LEFT JOIN Örneği

Üyeleri ve varsa ödeme kayıtlarını görüntülemek için LEFT JOIN kullanılır.

```
SELECT
    Uyeler.AdSoyad AS UyeAdi,
    Odemeler.Tutar,
    Odemeler.OdemeDurumu
FROM Uyeler
LEFT JOIN Odemeler
ON Uyeler.UyeID = Odemeler.UyeID;
```

LEFT JOIN, ödeme kaydı bulunmayan üyeleri de sonuçlarda gösterir. Bu üyelerin ödeme alanları NULL olabilir.

## 5. JOIN Türleri

- INNER JOIN: Her iki tabloda eşleşen kayıtları getirir.
    
- LEFT JOIN: Sol tablodaki tüm kayıtları ve sağ tablodaki eşleşen kayıtları getirir.
    
- RIGHT JOIN: Sağ tablodaki tüm kayıtları ve sol tablodaki eşleşen kayıtları getirir.
    
- FULL OUTER JOIN: Her iki tablodaki tüm kayıtları eşleştirerek getirir. MySQL'de doğrudan desteklenmez.
    

## 6. İlgili Notlar

- [[Veritabani-Olusturma-SQL]]
    
- [[Ornek-Veri-Ekleme-SQL]]
    
- [[Tablo-Iliskileri]]
    
- [[SELECT]]
    
- [[Uyeler-Tablosu]]
    
- [[Odemeler-Tablosu]]
    

## Etiketler

#uygulama #sql #join #veritabani #spor-salonu