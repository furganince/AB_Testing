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
- **Amaç:** İki grup arasındaki oran farkının istatistiksel olarak anlamlı olup olmadığını test eder
- **Kullanım:** CTR, Conversion Rate gibi oran verileri için
- **Hipotez:** 
  - H0 (Null): p1 = p2 (Gruplar arasında fark yoktur)
  - H1 (Alternative): p1 ≠ p2 (Gruplar arasında fark vardır)
- **Koşullar:** n×p ≥ 5 ve n×(1-p) ≥ 5
- **Test İstatistiği:** Z = (p1 - p2) / √[p(1-p)(1/n1 + 1/n2)]

#### Chi-Square Test (χ²)
- **Amaç:** Kategorik değişkenler arasında bağımlılık olup olmadığını test eder
- **Kullanım:** Grup ve Dönüşüm durumu gibi kategorik veriler için
- **Hipotez:**
  - H0: İki değişken bağımsızdır
  - H1: İki değişken bağımlıdır
- **Formül:** χ² = Σ[(O - E)² / E]
  - O: Gözlenen değer
  - E: Beklenen değer

#### T-Test (Independent Samples)
- **Amaç:** İki bağımsız grup arasındaki ortalama farkını test eder
- **Kullanım:** Sürekli değişkenler (harcama, süre, vb.) için
- **Koşullar:** Veriler normal dağılmalı, varyanslar homojen olmalı
- **Hypotez:**
  - H0: μ1 = μ2 (Ortalamalar eşittir)
  - H1: μ1 ≠ μ2 (Ortalamalar farklıdır)

#### Mannwhitneyu U-Test
- **Amaç:** T-test'in parametrik olmayan alternatifi
- **Kullanım:** Veriler normal dağılmadığında veya örneklem küçük olduğunda
- **Avantaj:** Dağılıma bağlı olmayan test (Non-parametric)

#### Güven Aralığı (Confidence Interval)
- **Amaç:** Parametre tahminin belirlediği aralığı belirler
- **Seviye:** %95 güven seviyesi (α = 0.05)
- **Formül:** Estimate ± (Critical Value × Standard Error)
- **Yorum:** %95 olasılıkla gerçek parametre bu aralık içinde yer alır

### 3.1 Varsayım Testleri (Assumption Tests)

#### Normallik Testi (Normality Test)

##### Shapiro-Wilk Test
- **Amaç:** Verinin normal dağılıp dağılmadığını test eder
- **Hipotez:**
  - H0: Veriler normal dağılmaktadır
  - H1: Veriler normal dağılmamaktadır
- **Örneklem Boyutu:** n ≤ 5000 için uygun
- **p > 0.05:** Normal dağılım varsayımı sağlanır

##### Anderson-Darling Test
- **Amaç:** Kuyruklar için daha hassas normallik testi
- **Avantaj:** Dağılım kuyrukları için daha duyarlı
- **Kullanım:** Finansal veriler ve aykırı değerleri içeren veriler için

##### Kolmogorov-Smirnov Test
- **Amaç:** Gözlenen dağılım ile teorik dağılım arasındaki maksimum farkı ölçer
- **Formül:** D = max|Fn(x) - F(x)|
- **Avantaj:** Büyük örneklemler için uygun (n > 5000)

#### Varyans Homojenliği Testi (Homogeneity of Variance)

##### Levene's Test
- **Amaç:** İki veya daha fazla grup arasında varyansın eşit olup olmadığını test eder
- **Hipotez:**
  - H0: σ1² = σ2² (Varyanslar eşittir)
  - H1: σ1² ≠ σ2² (Varyanslar farklıdır)
- **Avantaj:** Normal dağılıma bağlı değildir
- **p > 0.05:** Varyans homojenliği varsayımı sağlanır

##### Bartlett's Test
- **Amaç:** Varyans homojenliğini test eder (parametrik)
- **Kullanım:** Veriler normal dağılıysa
- **Dikkat:** Normal dağılmayan verilerde güvenilir değildir
- **Formül:** χ² = (N - k) × ln(Sp²) - Σ[(ni - 1) × ln(Si²)]

##### Fligner-Killeen Test
- **Amaç:** Levene's Test'in alternatifi
- **Avantaj:** Aykırı değerlere daha dirençli
- **Kullanım:** Ağır kuyruklu dağılımlar için

### 3.2 Homojenlik Testleri (Homogeneity Tests)

#### One-Way ANOVA (Varyans Analizi)
- **Amaç:** İkiden fazla grup arasında ortalama farkını test eder
- **Hipotez:**
  - H0: μ1 = μ2 = ... = μk (Tüm grup ortalamaları eşittir)
  - H1: En az bir grup ortalaması farklıdır
- **Koşullar:** 
  - Varyans homojenliği sağlanmalı
  - Veriler normal dağılmalı
- **Test İstatistiği:** F = MSB / MSW (Gruplar Arası / Gruplar İçi)

#### Kruskal-Wallis Test
- **Amaç:** ANOVA'nın parametrik olmayan alternatifi
- **Kullanım:** Normal dağılım varsayımı sağlanmadığında
- **Avantaj:** Sıralı (ordinal) veriler için uygun
- **Formül:** H = (12 / [n(n+1)]) × Σ[Ri²/ni] - 3(n+1)

#### Homogeneity of Proportions Test
- **Amaç:** İkiden fazla grup arasında oran homojenliğini test eder
- **Kullanım:** Kategorik veriler için
- **Test Türü:** Chi-Square Goodness of Fit

#### Brown-Forsythe Test
- **Amaç:** Varyans homojenliğini test eder (medyan tabanlı)
- **Avantaj:** Aykırı değerlere karşı robust
- **Kullanım:** Levene's Test'in alternatifi olarak

### 4. Sonuç Yorumlanması

- **p-değeri < 0.05:** Gruplar arasında istatistiksel olarak anlamlı bir fark vardır (H0 reddedilir)
- **p-değeri ≥ 0.05:** Gruplar arasında istatistiksel olarak anlamlı bir fark yoktur (H0 kabul edilir)
- **Etki Boyutu (Effect Size):** 
  - Cohen's d: Fark / Standart Sapma
  - Küçük: 0.2, Orta: 0.5, Büyük: 0.8
- **Güven Aralığı:** Sonucun güvenilirliğini ve aralığını belirler
- **Statistical Power:** %80 ve üzeri olmalı (β ≤ 0.2)

## Sonuç

A/B testleri sayesinde pazarlama kararları veri temelli hale getirilerek, işletmelerin daha verimli pazarlama stratejileri geliştirmesi mümkün kılınmaktadır.
