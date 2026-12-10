# Spor Salonu Örnek Veri Ekleme

## 1. Antrenörler Tablosuna Veri Ekleme

```
INSERT INTO Antrenorler (AdSoyad, UzmanlikAlani, Telefon)
VALUES
('Ahmet Yilmaz', 'Fitness', '05551111111'),
('Mehmet Demir', 'Vucut Gelistirme', '05552222222'),
('Ayse Kaya', 'Pilates', '05553333333');
```

## 2. Üyelik Paketleri Tablosuna Veri Ekleme

```
INSERT INTO UyelikPaketleri (PaketAdi, Sure, Ucret)
VALUES
('Aylik', 1, 1000.00),
('3 Aylik', 3, 2700.00),
('Yillik', 12, 9000.00);
```

## 3. Üyeler Tablosuna Veri Ekleme

```
INSERT INTO Uyeler
(AdSoyad, Telefon, KayitTarihi, PaketID, AntrenorID)
VALUES
('Ali Can', '05554444444', '2026-12-01', 1, 1),
('Zeynep Arslan', '05555555555', '2026-12-02', 2, 2),
('Burak Yildiz', '05556666666', '2026-12-03', 3, 1);
```

## 4. Ödemeler Tablosuna Veri Ekleme

```
INSERT INTO Odemeler
(UyeID, OdemeTarihi, Tutar, OdemeDurumu)
VALUES
(1, '2026-12-01', 1000.00, 'Odendi'),
(2, '2026-12-02', 2700.00, 'Odendi'),
(3, '2026-12-03', 9000.00, 'Bekliyor');
```

## 5. Eklenen Verileri Görüntüleme

```
SELECT * FROM Antrenorler;
SELECT * FROM UyelikPaketleri;
SELECT * FROM Uyeler;
SELECT * FROM Odemeler;
```

Bu sorgular, tablolara eklenen bütün kayıtları görüntüler.

## 6. İlgili Notlar

- [[Veritabani-Olusturma-SQL]]
    
- [[Spor-Salonu-Veritabani-Tasarimi]]
    
- [[Tablo-Iliskileri]]
    
- [[INSERT]]
    
- [[SELECT]]
    

## Etiketler

#uygulama #sql #veritabani #spor-salonu