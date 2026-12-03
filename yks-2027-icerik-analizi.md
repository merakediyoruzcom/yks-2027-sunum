# 2027 YKS — İçerik Analizi ve Düzenlenmiş Veri Referansı

Kaynak sunum: **@umutsahin.tr** (`2018–2026`, 24 slayt)  
Makine tarafından okunabilir veri seti: [yks-2027-veri-seti.json](./yks-2027-veri-seti.json)

---

## 1. Genel Bakış ve Sunum Mimarisi

24 slaytlık kaynak sunum, dört ana bölümden oluşan temiz bir anlatı omurgasına sahiptir:

1. **Puan Mekaniği (Slayt 1–10):** ÖSYM'nin 6 adımlı standart puan formülünden başlayarak resmî ağırlıkların (`SAY`, `EA`, `SÖZ`, `DİL`) 2024–2026 sınavlarında gerçekte nasıl saptığını ve 0 net yapan adayın taban puanındaki değişimi inceler.
2. **Son 7 TYT Konu Yoğunluğu (Slayt 11–17):** Salgın (`2020`) ve deprem (`2023`) yılları dışarıda bırakılarak kalan 7 TYT sınavındaki (`2018, 2019, 2021, 2022, 2024, 2025, 2026`) tüm derslerin yıllık ortalama soru sayılarını ve sıklıklarını (`x/7`) listeler.
3. **Sentez ve Kapanış (Slayt 18–19):** 255 konu içinden en çok soru gelen 84 konunun (`≈ 88 net`) 7 yıl ortalamasında 400 TYT puanı getirdiğini özetler ve geçen yılın zaman baskısına (uzun metinlere) dikkat çeker.
4. **9 Yıllık Katkı Ekleri (Slayt 20–24):** `2018–2026` döneminin tamamı için `TYT`, `SAY`, `EA`, `SÖZ` ve `DİL` puan türlerinde her testin tam netinin puana yüzde katkısını yıllık seri hâlinde verir.

---

## 2. Veri Tutarlılık Denetimi ve Editoryal Bulgular (Data QA)

Kaynak metin ve tablolar tek tek çapraz kontrol edildiğinde aşağıdaki yapısal ve editoryal bulgular ortaya çıkmaktadır:

- **Önemli Editoryal Tespit (Slayt 8 · SÖZ 2026):** Slayt üst başlığında *"2026'da SÖZ'de 4 test ağırlığından fazla puan getirdi"* ifadesi yer alırken alt notta *"Turuncu: 2026'da ağırlığından fazla puan getiren testler"* denmiştir. Tablo incelendiğinde resmî ağırlığını aşan **5 test** olduğu görülür:
  - **4 AYT testi:** Edebiyat (`%18,0 → %19,2`), Tarih-2 (`%8,0 → %9,1`), Coğrafya-2 (`%8,0 → %8,3`), Felsefe Grubu (`%9,0 → %12,9`).
  - **1 TYT testi:** Temel Matematik (`%13,2 → %14,0`).
  - *Öneri:* Slayt 8 başlığı *"2026'da SÖZ'de 4 AYT testi ağırlığından fazla puan getirdi"* şeklinde netleştirilmelidir.
- **Örneklem Ayrımı (`7 Sınav` vs `9 Yıl`):** Konu dağılımı tabloları (Slayt 11–17) `2020` ve `2023` çıkarılarak **7 sınav** üzerinden hesaplanmıştır. Puan katkısı tabloları (Slayt 5, 7, 8, 9 ve Ekler 20–24) ise **9 yılın tamamını (`2018–2026`)** içerir. İki bölüm birlikte okunurken örneklem farkı gözetilmelidir.
- **Yuvarlama ve Toplam Tutarlılığı:**
  - `SAY`, `EA`, `SÖZ` ve `DİL` için resmî ağırlıkların toplamı tam **`%100,0`** çıkmaktadır.
  - Konu dağılımı tablolarındaki 1 ondalık basamağa yuvarlanmış yıllık ortalamaların toplamı Türkçe'de `40,1`, Matematik+Geometri'de `40,0`, Sosyal'de `20,1`, Fen'de `20,1` şeklindedir; bu ±0,1 fark yalnızca tek basamak yuvarlamasından kaynaklanmaktadır ve tutarlıdır.
- **Stratejik Öne Çıkanlar:**
  - **SAY'da Sosyal Kaldıracı:** Resmî ağırlığı Türkçenin yarısı (`%6,8` vs `%13,2`) olmasına rağmen Sosyal'in 1 neti 3 yıldır Türkçeden fazla puan getirmiştir (`2024: 1,11 vs 1,10`; `2025: 1,27 vs 1,20`; `2026: 1,40 vs 1,22`). Nedeni, 2026'da adayların Sosyal'de `6–14 net` aralığına sıkışmasıdır.
  - **EA'da İkili Baskınlık:** 2026'da AYT Matematik (`%30,0`) + Edebiyat (`%20,1`) toplamı puanın **`%50,1`**'ini oluşturmuştur.
  - **SÖZ'de Felsefe Grubu Zirvesi:** 2026'da SÖZ'de 1 neti en yüksek puan getiren test **Felsefe Grubu (`4,05 puan/net`, `%12,9` katkı)** olmuştur.
  - **DİL'de TYT Etkisi:** 80 soruluk YDT'nin ağırlığı kâğıt üstünde `%60,0` iken 2026 katkısı **`%52,9`** (9 yıl ortalaması **`%51,8`**) düzeyinde kalmış; kalan pay TYT testlerine (`%47,1`) kaymıştır.
  - **Matematikte Uzun Kuyruk Tuzağı:** Temel Matematikte her biri yılda 1'den az sorulan **29 konu** birlikte yılda **`10,6`** soru getirerek Problemler (`10,3`) kadar yer kaplamaktadır.
  - **Pareto Özeti:** 255 konudan en çok soru gelen **84 konuyu (`%33`)** tam yapmak, 7 yıl ortalamasıyla yaklaşık **88 net** ve **400 TYT puanı** sağlamıştır.

---

## 3. Düzenlenmiş Puan ve Ağırlık Tabloları

### 3.1. ÖSYM 6 Adımlı Puan Hesaplama Akışı

| Adım | İşlem | Formül / Kural |
| :--- | :--- | :--- |
| **1** | Net hesabı | `Net = Doğru − Yanlış ÷ 4` |
| **2** | Ortalama ve standart sapma | Yalnız **son sınıf öğrencilerinin** netlerinden hesaplanır |
| **3** | Standart puan | `(Net − Ortalama) ÷ Standart Sapma × 10 + 50` |
| **4** | Ağırlıklandırma | Standart puanlar puan türünün test ağırlıklarıyla çarpılıp toplanır |
| **5** | Puan ölçekleme | `100–500` arasına yerleştirilir (en düşük `100`, en yüksek `500`) |
| **6** | OBP eklemesi | `Diploma notu × 5 × 0,12` (en fazla **`+60`** puan) |

### 3.2. Resmî ÖSYM Test Ağırlıkları (%)

| Oturum | Test (Soru) | SAY | EA | SÖZ | DİL |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **TYT** | Türkçe (40) | %13,2 | %13,2 | %13,2 | %13,2 |
| **TYT** | Sosyal Bilimler (20) | %6,8 | %6,8 | %6,8 | %6,8 |
| **TYT** | Temel Matematik (40) | %13,2 | %13,2 | %13,2 | %13,2 |
| **TYT** | Fen Bilimleri (20) | %6,8 | %6,8 | %6,8 | %6,8 |
| **AYT** | Matematik (40) | %30,0 | %30,0 | – | – |
| **AYT** | Fizik (14) | %10,0 | – | – | – |
| **AYT** | Kimya (13) | %10,0 | – | – | – |
| **AYT** | Biyoloji (13) | %10,0 | – | – | – |
| **AYT** | Edebiyat (24) | – | %18,0 | %18,0 | – |
| **AYT** | Tarih-1 (10) | – | %7,0 | %7,0 | – |
| **AYT** | Coğrafya-1 (6) | – | %5,0 | %5,0 | – |
| **AYT** | Tarih-2 (11) | – | – | %8,0 | – |
| **AYT** | Coğrafya-2 (11) | – | – | %8,0 | – |
| **AYT** | Felsefe Grubu (12) | – | – | %9,0 | – |
| **AYT** | Din / İlave Felsefe (6) | – | – | %5,0 | – |
| **YDT** | Yabancı Dil (80) | – | – | – | %60,0 |
| **Toplam** | **Tüm Testler** | **%100,0** | **%100,0** | **%100,0** | **%100,0** |

### 3.3. 2024–2026 Net Başına Puan ve Gerçek Katkılar

#### SAY Puanı

| Test (Soru) | Resmî Ağırlık | 2024 (1 Net) | 2025 (1 Net) | 2026 (1 Net) | 2026 Katkı | 9 Yıl Ort. |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Türkçe (40) | %13,2 | 1,10 | 1,20 | 1,22 | %12,9 | %12,4 |
| Sosyal Bilimler (20) | %6,8 | 1,11 | 1,27 | 1,40 | %7,4 | %6,7 |
| Temel Matematik (40) | %13,2 | 1,10 | 1,39 | 1,45 | %15,3 | %14,2 |
| Fen Bilimleri (20) | %6,8 | 1,19 | 1,07 | 1,16 | %6,1 | %6,5 |
| AYT Matematik (40) | %30,0 | 3,17 | 2,89 | 2,98 | %31,5 | %30,7 |
| Fizik (14) | %10,0 | 2,41 | 2,46 | 2,50 | %9,3 | %10,6 |
| Kimya (13) | %10,0 | 3,05 | 2,53 | 2,49 | %8,6 | %9,4 |
| Biyoloji (13) | %10,0 | 2,49 | 2,61 | 2,58 | %8,9 | %9,5 |

#### EA Puanı

| Test (Soru) | Resmî Ağırlık | 2024 (1 Net) | 2025 (1 Net) | 2026 (1 Net) | 2026 Katkı | 9 Yıl Ort. |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Türkçe (40) | %13,2 | 1,11 | 1,17 | 1,16 | %12,3 | %12,4 |
| Sosyal Bilimler (20) | %6,8 | 1,12 | 1,24 | 1,33 | %7,1 | %6,6 |
| Temel Matematik (40) | %13,2 | 1,12 | 1,35 | 1,38 | %14,6 | %14,0 |
| Fen Bilimleri (20) | %6,8 | 1,20 | 1,05 | 1,10 | %5,8 | %6,5 |
| AYT Matematik (40) | %30,0 | 3,20 | 2,83 | 2,83 | %30,0 | %30,5 |
| Edebiyat (24) | %18,0 | 2,76 | 2,89 | 3,16 | %20,1 | %18,5 |
| Tarih-1 (10) | %7,0 | 2,32 | 2,48 | 2,28 | %6,1 | %7,5 |
| Coğrafya-1 (6) | %5,0 | 2,48 | 2,80 | 2,46 | %3,9 | %4,0 |

#### SÖZ Puanı

| Test (Soru) | Resmî Ağırlık | 2024 (1 Net) | 2025 (1 Net) | 2026 (1 Net) | 2026 Katkı | 9 Yıl Ort. |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Türkçe (40) | %13,2 | 1,15 | 1,11 | 1,10 | %11,7 | %12,0 |
| Sosyal Bilimler (20) | %6,8 | 1,16 | 1,17 | 1,27 | %6,7 | %6,5 |
| Temel Matematik (40) | %13,2 | 1,16 | 1,29 | 1,32 | %14,0 | %13,7 |
| Fen Bilimleri (20) | %6,8 | 1,24 | 0,99 | 1,05 | %5,6 | %6,3 |
| Edebiyat (24) | %18,0 | 2,85 | 2,74 | 3,02 | %19,2 | %18,1 |
| Tarih-1 (10) | %7,0 | 2,40 | 2,35 | 2,18 | %5,8 | %7,3 |
| Coğrafya-1 (6) | %5,0 | 2,55 | 2,65 | 2,34 | %3,7 | %3,9 |
| Tarih-2 (11) | %8,0 | 2,95 | 3,73 | 3,12 | %9,1 | %9,9 |
| Coğrafya-2 (11) | %8,0 | 2,63 | 2,43 | 2,83 | %8,3 | %7,3 |
| Felsefe Grubu (12) | %9,0 | 3,59 | 3,69 | 4,05 | %12,9 | %10,9 |
| Din / İlave Felsefe (6) | %5,0 | 2,92 | 2,32 | 1,92 | %3,1 | %4,2 |

#### DİL Puanı

| Test (Soru) | Resmî Ağırlık | 2024 (1 Net) | 2025 (1 Net) | 2026 (1 Net) | 2026 Katkı | 9 Yıl Ort. |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Türkçe (40) | %13,2 | 1,49 | 1,51 | 1,41 | %14,5 | %15,1 |
| Sosyal Bilimler (20) | %6,8 | 1,50 | 1,60 | 1,63 | %8,4 | %8,1 |
| Temel Matematik (40) | %13,2 | 1,49 | 1,74 | 1,70 | %17,4 | %17,1 |
| Fen Bilimleri (20) | %6,8 | 1,61 | 1,35 | 1,34 | %6,9 | %7,9 |
| Yabancı Dil (YDT) (80) | %60,0 | 2,60 | 2,56 | 2,58 | %52,9 | %51,8 |

### 3.4. Taban Puan (0 Net Yapan Aday)

| Puan Türü | 2024 | 2025 | 2026 |
| :--- | :---: | :---: | :---: |
| **SAY** | 133,3 | 132,9 | **121,8** |
| **EA** | 132,3 | 129,3 | 123,6 |
| **SÖZ** | 130,4 | 129,6 | 122,8 |
| **DİL** | 110,6 | 105,9 | 109,7 |

---

## 4. Düzenlenmiş Son 7 TYT Konu Dağılımı (10 Ders)

*(Örneklem: `2018, 2019, 2021, 2022, 2024, 2025, 2026` — 7 sınav)*

### 4.1. Türkçe (40 Soru)

| Grup | Konu | Yıllık Ort. Soru | Sıklık |
| :--- | :--- | :---: | :---: |
| Okuma (32) | Paragrafta Anlam | 21,7 | 7/7 |
| Okuma (32) | Paragrafın Yapısı | 3,9 | 7/7 |
| Okuma (32) | Sözcükte Anlam | 3,9 | 7/7 |
| Okuma (32) | Cümlede Anlam | 2,3 | 7/7 |
| Yazım (4) | Noktalama İşaretleri | 2,0 | 7/7 |
| Yazım (4) | Yazım Kuralları | 2,0 | 7/7 |
| Dil Bilgisi (4) | Cümlenin Ögeleri | 1,3 | 6/7 |
| Dil Bilgisi (4) | Yapı Bilgisi (kök ve ekler) | 1,0 | 5/7 |
| Dil Bilgisi (4) | Sözcük Türleri ve Tamlamalar | 0,9 | 4/7 |
| Dil Bilgisi (4) | Fiilimsiler | 0,6 | 4/7 |
| Dil Bilgisi (4) | Ses Bilgisi | 0,4 | 3/7 |
| Dil Bilgisi (4) | Cümle Türleri | 0,1 | 1/7 |

### 4.2. Temel Matematik (30 Soru)

| Grup | Konu | Yıllık Ort. Soru | Sıklık |
| :--- | :--- | :---: | :---: |
| Problemler (10,3) | Yeni Nesil (Rutin Olmayan) | 2,4 | 6/7 |
| Problemler (10,3) | Sayı Problemleri | 1,4 | 6/7 |
| Problemler (10,3) | Yüzde Problemleri | 1,3 | 7/7 |
| Problemler (10,3) | Oran-Orantı Problemleri | 1,3 | 4/7 |
| Problemler (10,3) | Yaş Problemleri | 0,9 | 6/7 |
| Problemler (10,3) | Periyodik Problemler | 0,9 | 5/7 |
| Problemler (10,3) | Hareket Problemleri | 0,7 | 5/7 |
| Problemler (10,3) | Kombinasyon Problemleri | 0,6 | 3/7 |
| Problemler (10,3) | Küme Problemleri | 0,4 | 2/7 |
| Problemler (10,3) | Kesir Problemleri | 0,3 | 2/7 |
| Problemler (10,3) | Kâr-Zarar Problemleri | 0,1 | 1/7 |
| Diğer (19,6) | Üslü İfadeler | 1,4 | 7/7 |
| Diğer (19,6) | Rasyonel Sayılar | 1,3 | 6/7 |
| Diğer (19,6) | Merkezi Eğilim ve Yayılım Ölçüleri | 1,1 | 7/7 |
| Diğer (19,6) | Sayı Basamakları | 1,1 | 5/7 |
| Diğer (19,6) | Tek ve Çift Sayılar | 1,0 | 7/7 |
| Diğer (19,6) | Fonksiyon Grafikleri | 1,0 | 7/7 |
| Diğer (19,6) | Basit Olayların Olasılığı | 1,0 | 7/7 |
| Diğer (19,6) | İki Bilinmeyenli Denklemler | 1,0 | 5/7 |
| Diğer (19,6) | Diğer 29 konu (her biri yılda 1'den az) | 10,6 | 7/7 |

### 4.3. Geometri (10 Soru)

| Ünite | Öne Çıkan Alt Konular (7 Sınav Toplam) | Yıllık Ort. Soru | Sıklık |
| :--- | :--- | :---: | :---: |
| Üçgenler | Dik Üçgende Pisagor Teoremi (7) · Benzerlik Uygulamaları (5) | 4,6 | 7/7 |
| Dörtgenler ve Çokgenler | Çokgenler (7) · Dikdörtgende Alan (5) | 3,1 | 7/7 |
| Uzay Geometri (Katı Cisimler) | Dik Prizmalar (14) | 2,0 | 7/7 |
| Çember ve Daire | Rutin Olmayan Problemler (2) | 0,3 | 2/7 |
| Dönüşümler | Sıralı İkililer ve Kartezyen Çarpım (1) | 0,1 | 1/7 |

### 4.4. Tarih, Coğrafya, Felsefe ve Din Kültürü (Toplam 20 Soru)

| Ders | Ünite | Yıllık Ort. Soru | Sıklık |
| :--- | :--- | :---: | :---: |
| **Tarih (5)** | Millî Mücadele | 1,4 | 7/7 |
| Tarih | Selçuklu ve Osmanlı (6 ünite) | 1,1 | 7/7 |
| Tarih | İlk ve Orta Çağlarda Türk Dünyası | 1,0 | 7/7 |
| Tarih | Türklerin İslamiyet’i Kabulü | 0,9 | 6/7 |
| Tarih | Atatürkçülük ve Türk İnkılabı | 0,6 | 4/7 |
| **Coğrafya (5)** | Doğal Sistemler | 2,4 | 7/7 |
| Coğrafya | Beşerî Sistemler | 1,1 | 7/7 |
| Coğrafya | Çevre ve Toplum | 0,9 | 6/7 |
| Coğrafya | Küresel Ortam: Bölgeler ve Ülkeler | 0,6 | 4/7 |
| **Felsefe (5)** | Felsefenin Temel Konuları ve Problemleri | 4,0 | 7/7 |
| Felsefe | Felsefeyi Tanıma | 0,9 | 6/7 |
| Felsefe | MÖ 6. – MS 2. Yüzyıl Felsefesi | 0,1 | 1/7 |
| **Din Kültürü (5)** | Allah İnsan İlişkisi | 1,3 | 7/7 |
| Din Kültürü | Diğer 7 ünite | 1,1 | 5/7 |
| Din Kültürü | Ahlaki Tutum ve Davranışlar | 0,9 | 5/7 |
| Din Kültürü | İslam ve İbadet | 0,6 | 4/7 |
| Din Kültürü | Bilgi ve İnanç | 0,6 | 3/7 |
| Din Kültürü | Kur’an’a Göre Hz. Muhammed | 0,6 | 3/7 |

### 4.5. Fizik, Kimya ve Biyoloji (Toplam 20 Soru)

| Ders | Ünite | Yıllık Ort. Soru | Sıklık |
| :--- | :--- | :---: | :---: |
| **Fizik (7)** | Optik | 1,3 | 7/7 |
| Fizik | Hareket ve Kuvvet | 1,1 | 7/7 |
| Fizik | Isı ve Sıcaklık | 1,0 | 7/7 |
| Fizik | Basınç ve Kaldırma Kuvveti | 0,9 | 6/7 |
| Fizik | Madde ve Özellikleri | 0,7 | 5/7 |
| Fizik | Dalgalar | 0,7 | 5/7 |
| Fizik | Elektrostatik | 0,6 | 4/7 |
| Fizik | Elektrik ve Manyetizma | 0,4 | 3/7 |
| Fizik | Diğer 2 ünite | 0,3 | 2/7 |
| **Kimya (7)** | Kimyasal Türler Arası Etkileşimler | 1,1 | 7/7 |
| Kimya | Karışımlar | 1,1 | 7/7 |
| Kimya | Atom ve Periyodik Sistem | 1,1 | 7/7 |
| Kimya | Maddenin Hâlleri | 0,9 | 6/7 |
| Kimya | Asitler, Bazlar ve Tuzlar | 0,9 | 6/7 |
| Kimya | Kimyanın Temel Kanunları | 0,9 | 6/7 |
| Kimya | Kimya Bilimi | 0,7 | 5/7 |
| Kimya | Diğer 2 ünite | 0,3 | 2/7 |
| **Biyoloji (6)** | Hücre *(Prokaryot/ökaryot 3 · Hücre zarı 3)* | 1,3 | 7/7 |
| Biyoloji | Kalıtımın Genel İlkeleri *(Soyağacı 6 · Eşeye bağlı 1)* | 1,0 | 7/7 |
| Biyoloji | Ekosistem Ekolojisi *(Madde ve enerji akışı 4)* | 1,0 | 7/7 |
| Biyoloji | Hücre Bölünmeleri *(Mayoz 3 · Mitoz 2 · Eşeysiz 2)* | 1,0 | 7/7 |
| Biyoloji | Yaşam Bilimi Biyoloji *(Nükleik asitler 2 · Lipitler 2)* | 0,9 | 6/7 |
| Biyoloji | Canlılar Dünyası *(Mantarlar 2 · Sınıflandırma 2)* | 0,9 | 6/7 |

---

## 5. 9 Yıllık (2018–2026) Katkı Özet Tabloları (%)

### 5.1. TYT Puanı

| Test (Soru) | Ağırlık | 2018 | 2019 | 2020 | 2021 | 2022 | 2023 | 2024 | 2025 | 2026 | 9 Yıl Ort. |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Türkçe (40) | %33,0 | 31,3 | 30,7 | 32,0 | 27,7 | 32,1 | 32,3 | 32,8 | 31,9 | 30,7 | **%31,3** |
| Sosyal Bilimler (20) | %17,0 | 17,8 | 15,0 | 18,1 | 14,2 | 17,8 | 16,9 | 16,5 | 16,9 | 17,8 | **%16,8** |
| Temel Matematik (40) | %33,0 | 34,3 | 37,0 | 33,0 | 43,0 | 32,4 | 33,7 | 33,0 | 37,0 | 36,9 | **%35,6** |
| Fen Bilimleri (20) | %17,0 | 16,5 | 17,3 | 16,9 | 15,1 | 17,7 | 17,1 | 17,7 | 14,3 | 14,7 | **%16,4** |

### 5.2. SAY Puanı

| Test (Soru) | Ağırlık | 2018 | 2019 | 2020 | 2021 | 2022 | 2023 | 2024 | 2025 | 2026 | 9 Yıl Ort. |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Türkçe (40) | %13,2 | 11,7 | 12,2 | 13,7 | 11,1 | 12,7 | 12,8 | 12,0 | 13,1 | 12,9 | %12,4 |
| Sosyal Bilimler (20) | %6,8 | 6,7 | 5,9 | 7,7 | 5,7 | 7,0 | 6,6 | 6,1 | 6,9 | 7,4 | %6,7 |
| Temel Matematik (40) | %13,2 | 12,8 | 14,7 | 14,1 | 17,2 | 12,9 | 13,3 | 12,0 | 15,1 | 15,3 | **%14,2** |
| Fen Bilimleri (20) | %6,8 | 6,2 | 6,8 | 7,2 | 6,1 | 7,0 | 6,8 | 6,5 | 5,8 | 6,1 | %6,5 |
| AYT Matematik (40) | %30,0 | 31,5 | 29,5 | 26,8 | 33,2 | 27,6 | 30,2 | 34,6 | 31,5 | 31,5 | **%30,7** |
| Fizik (14) | %10,0 | 12,6 | 10,8 | 10,9 | 11,9 | 11,9 | 9,3 | 9,2 | 9,4 | 9,3 | **%10,6** |
| Kimya (13) | %10,0 | 9,3 | 10,1 | 8,9 | 7,8 | 10,2 | 10,2 | 10,8 | 9,0 | 8,6 | %9,4 |
| Biyoloji (13) | %10,0 | 9,3 | 9,9 | 10,6 | 7,0 | 10,8 | 10,8 | 8,8 | 9,2 | 8,9 | %9,5 |

### 5.3. EA Puanı

| Test (Soru) | Ağırlık | 2018 | 2019 | 2020 | 2021 | 2022 | 2023 | 2024 | 2025 | 2026 | 9 Yıl Ort. |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Türkçe (40) | %13,2 | 12,1 | 12,7 | 13,5 | 11,0 | 12,8 | 12,2 | 12,1 | 12,6 | 12,3 | %12,4 |
| Sosyal Bilimler (20) | %6,8 | 6,9 | 6,2 | 7,6 | 5,6 | 7,1 | 6,4 | 6,1 | 6,7 | 7,1 | %6,6 |
| Temel Matematik (40) | %13,2 | 13,3 | 15,2 | 13,9 | 17,0 | 12,9 | 12,8 | 12,2 | 14,6 | 14,6 | **%14,0** |
| Fen Bilimleri (20) | %6,8 | 6,4 | 7,1 | 7,1 | 6,0 | 7,0 | 6,4 | 6,5 | 5,7 | 5,8 | %6,5 |
| AYT Matematik (40) | %30,0 | 32,6 | 30,7 | 26,3 | 32,9 | 27,8 | 29,1 | 34,8 | 30,5 | 30,0 | **%30,5** |
| Edebiyat (24) | %18,0 | 17,3 | 17,4 | 18,7 | 16,6 | 20,2 | 19,7 | 18,0 | 18,7 | 20,1 | **%18,5** |
| Tarih-1 (10) | %7,0 | 7,7 | 7,2 | 8,7 | 7,7 | 8,7 | 8,6 | 6,3 | 6,7 | 6,1 | **%7,5** |
| Coğrafya-1 (6) | %5,0 | 3,7 | 3,5 | 4,3 | 3,3 | 3,6 | 4,8 | 4,0 | 4,5 | 3,9 | %4,0 |

### 5.4. SÖZ Puanı

| Test (Soru) | Ağırlık | 2018 | 2019 | 2020 | 2021 | 2022 | 2023 | 2024 | 2025 | 2026 | 9 Yıl Ort. |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Türkçe (40) | %13,2 | 12,3 | 13,0 | 12,7 | 10,9 | 11,9 | 11,6 | 12,4 | 12,0 | 11,7 | %12,0 |
| Sosyal Bilimler (20) | %6,8 | 7,0 | 6,3 | 7,2 | 5,6 | 6,6 | 6,1 | 6,3 | 6,3 | 6,7 | %6,5 |
| Temel Matematik (40) | %13,2 | 13,5 | 15,6 | 12,9 | 17,0 | 12,0 | 12,1 | 12,5 | 13,9 | 14,0 | **%13,7** |
| Fen Bilimleri (20) | %6,8 | 6,5 | 7,3 | 6,7 | 6,0 | 6,6 | 6,1 | 6,7 | 5,3 | 5,6 | %6,3 |
| Edebiyat (24) | %18,0 | 17,6 | 17,8 | 17,6 | 16,6 | 18,8 | 18,7 | 18,5 | 17,8 | 19,2 | **%18,1** |
| Tarih-1 (10) | %7,0 | 7,8 | 7,4 | 8,1 | 7,6 | 8,1 | 8,1 | 6,5 | 6,3 | 5,8 | **%7,3** |
| Coğrafya-1 (6) | %5,0 | 3,7 | 3,6 | 4,1 | 3,2 | 3,3 | 4,6 | 4,1 | 4,3 | 3,7 | %3,9 |
| Tarih-2 (11) | %8,0 | 10,9 | 8,6 | 9,5 | 12,6 | 10,0 | 8,7 | 8,8 | 11,1 | 9,1 | **%9,9** |
| Coğrafya-2 (11) | %8,0 | 7,2 | 7,1 | 6,7 | 6,6 | 6,3 | 8,4 | 7,8 | 7,2 | 8,3 | %7,3 |
| Felsefe Grubu (12) | %9,0 | 10,2 | 8,8 | 9,1 | 10,1 | 12,0 | 11,3 | 11,6 | 12,0 | 12,9 | **%10,9** |
| Din / İlave Felsefe (6) | %5,0 | 3,3 | 4,6 | 5,5 | 3,8 | 4,5 | 4,3 | 4,7 | 3,8 | 3,1 | %4,2 |

### 5.5. DİL Puanı

| Test (Soru) | Ağırlık | 2018 | 2019 | 2020 | 2021 | 2022 | 2023 | 2024 | 2025 | 2026 | 9 Yıl Ort. |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Türkçe (40) | %13,2 | 15,2 | 15,4 | 15,5 | 14,5 | 15,0 | 15,1 | 15,3 | 15,3 | 14,5 | **%15,1** |
| Sosyal Bilimler (20) | %6,8 | 8,6 | 7,5 | 8,7 | 7,4 | 8,3 | 7,9 | 7,7 | 8,1 | 8,4 | **%8,1** |
| Temel Matematik (40) | %13,2 | 16,7 | 18,0 | 16,0 | 22,5 | 15,1 | 15,7 | 15,3 | 17,7 | 17,4 | **%17,1** |
| Fen Bilimleri (20) | %6,8 | 8,0 | 8,7 | 8,1 | 7,9 | 8,3 | 7,9 | 8,3 | 6,9 | 6,9 | **%7,9** |
| Yabancı Dil (YDT) (80) | %60,0 | 51,5 | 50,4 | 51,7 | 47,6 | 53,4 | 53,4 | 53,4 | 52,0 | 52,9 | %51,8 |
