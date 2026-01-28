# AB Testing Projesi

A/B Test (Bölünmüş Test) analiziyle kampanya performansını ölçen ve istatistiksel olarak anlamlı sonuçlar elde eden bir proje.

## Proje Tanımı

İşletmeler, farklı pazarlama stratejilerinin hangisinin daha etkili olduğunu belirlemek için A/B testleri kullanırlar. Bu projede, kontrol grubu ve test grubu arasındaki farkı istatistiksel yöntemlerle analiz ederek hangi stratejinin daha başarılı olduğu belirlenmeye çalışılmaktadır.

A/B testi yaparak, pazarlama kampanyalarının performansını karşılaştırmalı olarak değerlendirmek ve veri temelli kararlar almak mümkün hale gelmektedir.

## Veri Seti

**Kaynak:** A/B Test kampanya verisi

### Veri Seti Özellikleri

- **Grup:** Kontrol grubu (A) veya Test grubu (B)
- **Tıklanma:** Kullanıcıların reklama tıklama sayısı
- **Dönüşüm:** Satın alma veya hedef eyleme dönüşen kullanıcı sayısı
- **Tarih:** Test yapıldığı tarih aralığı

## Metodoloji

### 1. Veri Hazırlama
- A ve B gruplarının ayrı ayrı tanımlanması
- Tıklanma ve dönüşüm verilerinin kontrol edilmesi
- Veri tutarlılığı ve bütünlüğünün sağlanması

### 2. Temel Metrikler

**Click-Through Rate (CTR):** 
- Formül: (Tıklanma Sayısı / Gösterim Sayısı) × 100
- Reklama tıklayan kullanıcıların yüzdesini gösterir

**Conversion Rate:**
- Formül: (Dönüşüm Sayısı / Tıklanma Sayısı) × 100
- Tıklayan kullanıcıların satın almaya dönüşüm yüzdesini gösterir

**Cost Per Acquisition (CPA):**
- Formül: Toplam Maliyet / Dönüşüm Sayısı
- Her bir dönüşüm için harcanan ortalama maliyet

### 3. İstatistiksel Testler

#### Two-Sample Proportion Z-Test
- İki grup arasındaki oran farkının anlamlı olup olmadığını test eder
- Hipotez: H0: p1 = p2 (Gruplar arasında fark yoktur)

#### Güven Aralığı (Confidence Interval)
- %95 güven seviyesinde sonuçların güvenilirliğini belirler
- Sonuç aralığını tanımlar

### 4. Sonuç Yorumlanması

- **p-değeri < 0.05:** Gruplar arasında istatistiksel olarak anlamlı bir fark vardır
- **p-değeri ≥ 0.05:** Gruplar arasında istatistiksel olarak anlamlı bir fark yoktur
- **Etki Boyutu:** Farkın büyüklüğü ve uygulamada ne kadar önemli olduğu

## Sonuç

A/B testleri sayesinde pazarlama kararları veri temelli hale getirilerek, işletmelerin daha verimli pazarlama stratejileri geliştirmesi mümkün kılınmaktadır.
