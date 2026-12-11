# Spor Salonu Raporlama Sorguları

## 1. Toplam Üye Sayısını Bulma

COUNT() fonksiyonu kullanılarak spor salonundaki toplam üye sayısı bulunabilir.

```
SELECT COUNT(*) AS ToplamUye
FROM Uyeler;
```

## 2. Toplam Ödeme Tutarını Hesaplama

SUM() fonksiyonu ile tüm ödeme kayıtlarının toplam tutarı hesaplanır.

```
SELECT SUM(Tutar) AS ToplamOdeme
FROM Odemeler;
```

## 3. Paketlere Göre Üye Sayısı

GROUP BY kullanılarak üyeler seçtikleri paketlere göre gruplandırılır.

```
SELECT PaketID, COUNT(*) AS UyeSayisi
FROM Uyeler
GROUP BY PaketID;
```

## 4. Üye Sayısı Belirli Bir Değerden Fazla Olan Paketler

HAVING, gruplandırma işleminden sonra gruplara koşul uygulamak için kullanılır.

```
SELECT PaketID, COUNT(*) AS UyeSayisi
FROM Uyeler
GROUP BY PaketID
HAVING COUNT(*) > 1;
```

## 5. Ödemeleri Büyükten Küçüğe Sıralama

ORDER BY ile sonuçlar belirli bir sütuna göre sıralanır.

```
SELECT *
FROM Odemeler
ORDER BY Tutar DESC;
```

## 6. İlk Üç Ödeme Kaydını Görüntüleme

LIMIT, sonuçlarda gösterilecek kayıt sayısını sınırlar.

```
SELECT *
FROM Odemeler
ORDER BY Tutar DESC
LIMIT 3;
```

## 7. İlgili Notlar

- [[Agregasyon-Fonksiyonlari]]
    
- [[SELECT]]
    
- [[WHERE]]
    
- [[Tablo-Iliskileri]]
    
- [[Odemeler-Tablosu]]
    
- [[Uyeler-Tablosu]]
    

## Etiketler

#uygulama #sql #raporlama #veritabani #spor-salonu