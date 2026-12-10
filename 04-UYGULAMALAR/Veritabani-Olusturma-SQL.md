# Spor Salonu Veritabanı Oluşturma

## 1. Veritabanının Oluşturulması

Spor salonu sisteminde kullanılacak veritabanı aşağıdaki SQL komutuyla oluşturulur.

```
CREATE DATABASE SporSalonuDB;

USE SporSalonuDB;
```

## 2. Antrenörler Tablosu

```
CREATE TABLE Antrenorler (
    AntrenorID INT PRIMARY KEY AUTO_INCREMENT,
    AdSoyad VARCHAR(100) NOT NULL,
    UzmanlikAlani VARCHAR(100),
    Telefon VARCHAR(20)
);
```

Bu tablo, spor salonunda çalışan antrenörlerin bilgilerini saklar.

## 3. Üyelik Paketleri Tablosu

```
CREATE TABLE UyelikPaketleri (
    PaketID INT PRIMARY KEY AUTO_INCREMENT,
    PaketAdi VARCHAR(50) NOT NULL,
    Sure INT NOT NULL,
    Ucret DECIMAL(10,2) NOT NULL
);
```

Bu tablo, üyelik paketlerinin adını, süresini ve ücretini saklar.

## 4. Üyeler Tablosu

```
CREATE TABLE Uyeler (
    UyeID INT PRIMARY KEY AUTO_INCREMENT,
    AdSoyad VARCHAR(100) NOT NULL,
    Telefon VARCHAR(20),
    KayitTarihi DATE NOT NULL,
    PaketID INT NOT NULL,
    AntrenorID INT NOT NULL,
    FOREIGN KEY (PaketID) REFERENCES UyelikPaketleri(PaketID),
    FOREIGN KEY (AntrenorID) REFERENCES Antrenorler(AntrenorID)
);
```

Bu tablo, spor salonuna kayıtlı üyelerin bilgilerini saklar.

PaketID ve AntrenorID alanları Foreign Key olarak kullanılır.

## 5. Ödemeler Tablosu

```
CREATE TABLE Odemeler (
    OdemeID INT PRIMARY KEY AUTO_INCREMENT,
    UyeID INT NOT NULL,
    OdemeTarihi DATE NOT NULL,
    Tutar DECIMAL(10,2) NOT NULL,
    OdemeDurumu VARCHAR(30),
    FOREIGN KEY (UyeID) REFERENCES Uyeler(UyeID)
);
```

Bu tablo, üyelerin ödeme işlemlerini takip etmek için kullanılır.

## 6. Tabloların Oluşturulma Sırası

1. Antrenorler
    
2. UyelikPaketleri
    
3. Uyeler
    
4. Odemeler
    

Ana tablolar önce oluşturulur. Diğer tablolar bu tablolara Foreign Key aracılığıyla bağlanır.

## 7. İlgili Notlar

- [[Spor-Salonu-Veritabani-Tasarimi]]
    
- [[Tablo-Iliskileri]]
    
- [[Uyeler-Tablosu]]
    
- [[Antrenorler-Tablosu]]
    
- [[UyelikPaketleri-Tablosu]]
    
- [[Odemeler-Tablosu]]
    
- [[SELECT]]
    
- [[INSERT]]
    

## Etiketler

#uygulama #sql #veritabani #spor-salonu