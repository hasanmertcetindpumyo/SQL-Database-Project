# Spor Salonu Veritabanı Tasarımı

## 1. Projenin Amacı

Bu projenin amacı, bir spor salonunun üye, antrenör (PT), üyelik paketi ve ödeme bilgilerinin düzenli şekilde saklanmasını ve yönetilmesini sağlayan ilişkisel bir veritabanı tasarlamaktır.

Veritabanı sayesinde üye bilgileri takip edilebilir, üyelik paketleri görüntülenebilir, ödeme kayıtları kontrol edilebilir, yeni üye kaydı yapılabilir, üye kayıtları düzenlenebilir.

## 2. Veritabanı Tabloları

### 1. Üyeler Tablosu

Spor salonuna kayıtlı kişilerin bilgilerini tutar.

- UyeID
    
- AdSoyad
    
- Telefon
    
- KayitTarihi
    
- PaketID
    
- AntrenorID
    

### 2. Antrenorler Tablosu

Spor salonunda çalışan antrenörlerin bilgilerini tutar.

- AntrenorID
    
- AdSoyad
    
- UzmanlikAlani
    
- Telefon
    

### 3. UyelikPaketleri Tablosu

Spor salonunda sunulan üyelik paketlerini tutar.

- PaketID
    
- PaketAdi
    
- Sure
    
- Ucret
    

### 4. Odemeler Tablosu

Üyelerin yaptığı ödeme işlemlerini tutar.

- OdemeID
    
- UyeID
    
- OdemeTarihi
    
- Tutar
    
- OdemeDurumu
    

## 3. Tablolar Arasındaki İlişkiler

- Bir antrenör birden fazla üyeyle ilgilenebilir.
    
- Bir üyelik paketi birden fazla üye tarafından seçilebilir.
    
- Bir üye birden fazla ödeme kaydına sahip olabilir.
    

Tablolar arasındaki ilişkiler sayesinde veriler düzenli ve bağlantılı şekilde saklanabilir.

## 4. Kullanılacak SQL Komutları

Projede aşağıdaki SQL komutlarından yararlanılacaktır.

- [[SELECT]]
    
- [[WHERE]]
    
- [[INSERT]]
    
- [[UPDATE]]
    
- [[DELETE]]
    

## 5. Proje Hedefi

Spor salonunun temel işlemlerini yönetebilen, ilişkisel veritabanı mantığına uygun ve örnek SQL sorgularıyla desteklenen bir veritabanı tasarımı hazırlamaktır.

## Etiketler

#uygulama #sql #veritabani #spor-salonu