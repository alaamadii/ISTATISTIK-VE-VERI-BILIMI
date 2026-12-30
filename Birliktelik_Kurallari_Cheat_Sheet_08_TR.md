# CHEAT SHEET 08 — BİRLİKTELİK KURALLARI: SUPPORT, CONFIDENCE, LIFT, APRIORI

**Kaynak:** Birliktelik Kuralı.ppt, 16 slayt (özellikle 1–11, 15–16).
**Amaç:** Bir işlem tablosu verilince destek, güven ve kaldıraç hesaplamak; Apriori Cₖ/Lₖ tablolarını oluşturmak.

## 1. Birliktelik Kuralı Nedir?

**Birliktelik kuralları (Association Rules):** İşlemlerde (transactions) öğelerin birlikte bulunma örüntülerini keşfetme. Örneğin market sepeti analizinde **Süt → Yumurta**.

- **D / veritabanı:** İşlem kümesi.
- **T₁, T₂:** İşlem / sepet.
- **X, Y:** Ürün/öğe kümeleri; kural X → Y, genellikle X∩Y=∅.
- **X = öncül (antecedent), Y = sonuç (consequent).**
- **n(X):** X'in tüm öğelerini içeren işlem sayısı.
- **N=|D|:** Toplam işlem sayısı.

**Önemli:** X → Y, kesin neden–sonuç veya Y → X anlamına gelmez.

## 2. Üç Temel Ölçü (slayt 3)

| Ad | Formül | Soru |
|---|---|---|
| **Destek / Support (s)** | n(X∪Y)/N = P(X∩Y) | Tüm sepetlerin kaçı X ve Y'yi birlikte içeriyor? |
| **Güven / Confidence (c)** | n(X∪Y)/n(X) = P(Y|X) | X olan sepetlerin kaçı Y de içeriyor? |
| **Kaldıraç / Lift** | Support(X∪Y)/(Support(X)·Support(Y)) = Confidence(X→Y)/Support(Y) | Y, X varken bağımsız beklentiye göre ne kadar sık? |

**Lift yorumlama:** Lift>1 pozitif birliktelik, =1 bağımsızlığa denk sıklık, <1 negatif birliktelik. Lift koşullu olasılık değildir; 1'i aşabilir.

**Sınav kuralları:**
- Support(X→Y) = Support(Y→X); **yön değişince support değişmez**.
- Confidence(X→Y) ve Confidence(Y→X) **genellikle farklıdır**.
- Lift(X→Y)=Lift(Y→X) (aynı iki öğe kümesi).
- Confidence paydası **toplam değil, yalnızca öncül X'in sayısıdır**.
- Min support ve min confidence eşiklerini **ayrı ayrı** kontrol et.

## 3. Slayt 4 — Dört Sepet Üzerinden Tam Çözüm

| İşlem | Ürünler |
|---|---|
| T1 | Süt, Ekmek, Yumurta |
| T2 | Süt, Yumurta |
| T3 | Süt, Şeker |
| T4 | Ekmek, Yağ |

N=4; n(Süt)=3; n(Yumurta)=2; n(Süt∪Yumurta)=2.

**Süt → Yumurta:**
1. Support = 2/4 = **%50**.
2. Confidence = 2/3 ≈ **%66.67** (slayt %66'ya yuvarlamış).
3. Support(Süt)=3/4; Support(Yumurta)=2/4.
4. Lift = (2/4)/[(3/4)(2/4)] = **4/3 ≈ 1.3333**.

**Yumurta → Süt:**
1. Support = **%50** (aynı).
2. Confidence = 2/2 = **%100**.
3. Lift = **4/3** (aynı).

**Sınav tuzağı:** %100 confidence, X içeren her sepette Y bulunduğu anlamına gelir; tüm sepetlerde X bulunduğu anlamına **gelmez**.

## 4. Apriori Algoritması (slayt 5–14)

**Amaç:** Minimum destek eşiğini karşılayan sık öğe kümelerini bulup onlardan birliktelik kuralları türetmek.

- **Cₖ:** k elemanlı **aday (candidate)** kümeler.
- **Lₖ:** Minimum desteği sağlayan **sık (frequent)** kümeler.
- **Join:** Lₖ₋₁ kümelerinden adayları üret.
- **Prune / budama:** Her (k−1) alt kümesi sık değilse aday k-kümesini ele.
- **Apriori ilkesi:** Sık bir kümenin her alt kümesi sıktır. Sık olmayan kümenin hiçbir üst kümesi sık olamaz.

**Ders slaytı 5 — 9 işlem:**

| İşlem | Öğeler |
|---|---|
| T1 | I1,I2,I5 |
| T2 | I2,I4 |
| T3 | I2,I3 |
| T4 | I1,I2,I4 |
| T5 | I1,I3 |
| T6 | I2,I3 |
| T7 | I1,I3 |
| T8 | I1,I2,I3,I5 |
| T9 | I1,I2,I3 |

Dersin C₂/L₂ örneğiyle uyumlu olacak şekilde **min support count=2** kullanarak çözelim.

**C₁ sayımları:**
- I1:6, I2:7, I3:6, I4:2, I5:2.
- Hepsi ≥2 → L₁ hepsidir.

**C₂ sayımları:**

| Küme | Sayı | L₂? |
|---|---:|---|
| {I1,I2} | 4 | Evet |
| {I1,I3} | 4 | Evet |
| {I1,I4} | 1 | Hayır |
| {I1,I5} | 2 | Evet |
| {I2,I3} | 4 | Evet |
| {I2,I4} | 2 | Evet |
| {I2,I5} | 2 | Evet |
| {I3,I4} | 0 | Hayır |
| {I3,I5} | 1 | Hayır |
| {I4,I5} | 0 | Hayır |

**L₂ =** {12,13,15,23,24,25}.

**C₃ oluştururken:**
- {1,2,3}: alt kümeler {1,2},{1,3},{2,3} L₂'de → aday kalır.
- {1,2,5}: {1,2},{1,5},{2,5} L₂'de → aday kalır.
- {1,3,5}: {3,5} L₂'de **değil** → budanır.
- {2,3,4}: {3,4} L₂'de değil → budanır.
- {2,3,5}: {3,5} L₂'de değil → budanır.
- {2,4,5}: {4,5} L₂'de değil → budanır.

**Adayların gerçek sayımı:** n({1,2,3})=2 (T8,T9); n({1,2,5})=2 (T1,T8). Dolayısıyla **L₃={123,125}**.

L₄ üretilemez: 4 elemanlı bir kümenin tüm üçlü alt kümeleri L₃'te bulunmuyor. **Dur.**

## 5. Sık Kümeden Kurallar Üretme (slayt 11)

{I1,I2,I5} destek sayısı **2**; toplam 9 işlem.

| Kural | Confidence hesabı | Sonuç |
|---|---|---:|
| I1,I2 → I5 | 2/4 | %50 |
| I1,I5 → I2 | 2/2 | %100 |
| I2,I5 → I1 | 2/2 | %100 |
| I1 → I2,I5 | 2/6 | %33.33 |
| I2 → I1,I5 | 2/7 | %28.57 |
| I5 → I1,I2 | 2/2 | %100 |

**Altı kuralın support'u aynı:** 2/9 ≈ **%22.22**. Confidence paydaları **öncüle göre** farklıdır.

**Sınav çözüm reçetesi:**
1. N'yi belirle.
2. Ürünlerin geçtiği işlemleri say.
3. C₁→L₁, sonra C₂→L₂, C₃→L₃... yap.
4. Apriori budamasını uygula.
5. Sık itemset'in iki boş olmayan ayrık parçaya ayrılmasıyla X→Y yaz.
6. Support, Confidence, gerekirse Lift hesapla.
7. Verilen minimum eşikleri karşılayan kuralları seç.

## 6. Diğer Algoritmalar ve Türler (slayt 15–16)

**Slayt 15 algoritma adları:** AIS, Apriori, Apriori_TID, Apriori_Hybrid, OCD, SETM, DHP (hash tablosu), Partition (iki tarama), MONET, Sampling, DIC, MaxClique, Max-Miner, Carma.

**Slayt 16 kural türleri:** Hiyerarşik; Sınırlandırılmış; Nicel; Sıralı Örüntüler; Periyodik; Ağırlıklandırılmış; Negatif Birliktelik Kuralları.

**Ayrım:** Association kuralı çoğunlukla birlikte görülmeye; sıralı örüntü olayların sırasına odaklanır.

## 7. Mini Deneme (Cevaplı)

1. 20 işlemde A=8, B=10, AB=6. Support(A→B)? **6/20=%30**.
2. Aynı veride Confidence(A→B)? **6/8=%75**.
3. Confidence(B→A)? **6/10=%60**.
4. Lift(A→B)? **0.30/(0.40×0.50)=1.5**.
5. minSup=%35, minConf=%70 ise A→B geçerli mi? **Hayır; support %30 < %35.**
6. {A,B,C} sık fakat {A,C} sık değil deniyor; tutarlı mı? **Hayır; Apriori ilkesine aykırı.**
7. Cₖ ile Lₖ farkı? **Aday / minimum desteği geçen sık öğe kümeleri.**
8. Support ve Confidence yön değiştirdiğinde hangisi sabit? **Support**.

## Kontrol Listesi
- [ ] İşlem sayısı ile müşteri sayısını ayırt ederim; soruda ölçüt olarak ne verilmişse onu kullanırım.
- [ ] Support, Confidence, Lift'i sayma tablosundan çıkarırım.
- [ ] Confidence'da yön etkisini bilirim.
- [ ] Apriori join, prune, Lₖ hesaplarını yaparım.
- [ ] Minimum destek / güven eşiklerini uygularım.

**Kaynak notu:** Dört sepet, dokuz işlem ve altı kural örneği ders slaytındandır. Açık min support count=2 varsayımı, bazı ayrıntılı ara sayımlar ve mini deneme öğrenme için tamamlanmıştır.