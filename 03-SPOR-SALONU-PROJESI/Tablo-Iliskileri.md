# Spor Salonu Veritabanı Tablo İlişkileri

## 1. Tablolar Arasındaki İlişkiler

Spor salonu veritabanında dört temel tablo bulunmaktadır:

- Uyeler
    
- Antrenorler
    
- UyelikPaketleri
    
- Odemeler
    

Bu tablolar, Primary Key (PK) ve Foreign Key (FK) alanları kullanılarak birbirine bağlanmıştır.

## 2. İlişki Türleri

**Antrenorler - Uyeler**

Bir antrenör birden fazla üyeyle ilgilenebilir. Her üye ise bir antrenöre bağlıdır.

**UyelikPaketleri - Uyeler**

Bir üyelik paketi birden fazla üye tarafından seçilebilir. Her üye bir üyelik paketine sahiptir.

**Uyeler - Odemeler**

Bir üye birden fazla ödeme işlemi gerçekleştirebilir. Her ödeme kaydı yalnızca bir üyeye aittir.

## 3. İlişki Diyagramı

```
erDiagram
    ANTRENORLER ||--o{ UYELER : ilgilenir
    UYELIK_PAKETLERI ||--o{ UYELER : secilir
    UYELER ||--o{ ODEMELER : yapar
```

## 4. İlgili Notlar

- [[Spor-Salonu-Veritabani-Tasarimi]]
    
- [[Uyeler-Tablosu]]
    
- [[Antrenorler-Tablosu]]
    
- [[UyelikPaketleri-Tablosu]]
    
- [[Odemeler-Tablosu]]
    

## Etiketler

#uygulama #veritabani #spor-salonu #sql