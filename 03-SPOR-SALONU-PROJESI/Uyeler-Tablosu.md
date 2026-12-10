# Üyeler Tablosu

## 1. Tablo Hakkında

Üyeler tablosu, spor salonuna kayıtlı kişilerin temel bilgilerini saklamak için oluşturulmuştur.

Her üyeye özel bir üye numarası verilir. Bu numara sayesinde üyeler birbirinden ayırt edilir.

## 2. Tablo Alanları

|Alan Adı|Veri Türü|Açıklama|
|---|---|---|
|UyeID|INT|Üye numarası|
|AdSoyad|VARCHAR(100)|Üyenin adı ve soyadı|
|Telefon|VARCHAR(20)|Telefon numarası|
|KayitTarihi|DATE|Kayıt tarihi|
|PaketID|INT|Üyelik paketi numarası|
|AntrenorID|INT|Sorumlu antrenör numarası|
Bilgi notu: 'AntrenorID' kısmı daha kısa bir aramayla sonuç bulabilmek için 'PTID' olarak yazılabilir.
## 3. Anahtarlar

**Primary Key (PK):**

UyeID alanı tablonun birincil anahtarıdır. Her üyeye özel bir numara verilmesini sağlar.

**Foreign Key (FK):**

- PaketID, UyelikPaketleri tablosuyla bağlantı kurar.
    
- AntrenorID, Antrenorler tablosuyla bağlantı kurar.
    

## 4. Örnek SQL Sorgusu

```
SELECT * FROM Uyeler;
```

Bu sorgu, üyeler tablosundaki bütün kayıtları görüntüler.

## 5. Örnek Üye Kayıtları

|UyeID|AdSoyad|PaketID|
|---|---|---|
|1|Ahmet Yılmaz|1|
|2|Mehmet Demir|2|
|3|Ayşe Kaya|1|
Bilgi Notu: 'PaketID' olarak belirtilen alan adı, üyelik paketinin süresince ID isimlendirilmesi yapılırsa, daha kolay bir erişim sağlayabilir.

Örnek: 'PaketID'si '3' olan bir ID verisinin temsil ettiği paket süresi 3 ay, 3 hafta olabilir.
## 6. İlgili Konular

- [[Spor-Salonu-Veritabani-Tasarimi]]
    
- [[DBMS-Nedir]]
    
- [[Iliskisel-Veritabani]]
    
- [[SELECT]]
    
- [[WHERE]]
    

## Etiketler

#uygulama #veritabani #spor-salonu #sql