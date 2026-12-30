# CHEAT SHEET 07 — KÜMELEME (CLUSTERING)

**Kaynak:** Kümeleme(2).pptx — 6. Bölüm, 31 slayt (özellikle 3–31).
**Kapsam:** Kümeleme çözümlemesi, uzaklıklar, uzaklık matrisi, tek/tam bağlantı, k-ortalamalar. **Sınav yöntemi:** adım adım hesaplama ve yorumlama.

## 1. Kavram Haritası

Veri → Benzerlik / uzaklık ölçüsü → Kümeleme algoritması → Kümeler → Sonuçların değerlendirilmesi.

- **Kümeleme:** Benzer gözlemleri aynı grupta, farklı olanları ayrı grupta birleştirme. **Denetimsiz öğrenme (unsupervised)**; önceden sınıf etiketi verilmez.
- **Sınıflandırma:** Sınıf etiketi bilinen örneklerden öğrenme (**denetimli**). KNN sınıflandırması, hiyerarşik kümelemedeki *en yakın komşu bağlantısı* ile aynı algoritma değildir.
- **Hiyerarşik (aşamalı):** Önce her gözlem ayrı küme, sonra kümeleri birleştirme (birleştirici/agglomerative); ya da büyük kümeyi bölme (ayırıcı/divisive). Birleşme sırasını **dendrogram** gösterir.
- **Hiyerarşik olmayan:** Örneğin **k-ortalamalar (k-means)**; başlangıçta küme sayısı k verilir.

## 2. Veri Matrisi ve Uzaklık Matrisi (slayt 4–5)

n gözlem, p değişken: X matrisi n×p. **d(i,j)**, i ve j gözlemleri arasındaki uzaklıktır. D uzaklık matrisi n×n'dir.

- **Simetrik:** d(i,j)=d(j,i).
- **Köşegen:** d(i,i)=0.
- **Uzaklıklar negatif olamaz.** Bu nedenle yalnızca alt (veya üst) üçgeni yazmak yeterlidir.
- n nokta için birbirinden farklı uzaklık sayısı **n(n−1)/2**.

## 3. Uzaklık Ölçüleri (slayt 6–11)

| Ölçü | Formül | Kullanım |
|---|---|---|
| **Öklit (Euclidean)** | d(i,j)=√Σₖ(xᵢₖ−xⱼₖ)² | Doğrusal/kuş uçuşu uzaklık |
| **Manhattan** | d(i,j)=Σₖ abs(xᵢₖ−xⱼₖ) | Mutlak farkların toplamı |
| **Minkowski** | d(i,j)=[Σₖ abs(xᵢₖ−xⱼₖ)^m]^(1/m) | m≥1 için genel uzaklık ailesi |

**Önemli:** Minkowski m=1 → Manhattan, m=2 → Öklit. Slayt 11, **m=3** kullanır.

**Slayttaki 5 gözlem (8–11):**

| Gözlem | A | B | C |
|---:|---:|---:|---:|
| 1 | 2 | 3 | 1 |
| 2 | 4 | 1 | 3 |
| 3 | 5 | 7 | 3 |
| 4 | 4 | 8 | 2 |
| 5 | 3 | 9 | 5 |

**1 ve 2:**
- Öklit: √[(4−2)²+(1−3)²+(3−1)²] = √12 ≈ **3.46**.
- Manhattan: abs(4−2)+abs(1−3)+abs(3−1)=**6**.
- Minkowski m=3: (2³+2³+2³)^(1/3)=**∛24 ≈2.8845**.
- Öklit d(1,3)=√[(2−5)²+(3−7)²+(1−3)²]=√29≈**5.39**.

**Slayt 9 Öklit uzaklıkları (alt üçgen):**

| | 1 | 2 | 3 | 4 | 5 |
|---|---:|---:|---:|---:|---:|
| 1 | 0 | | | | |
| 2 | 3.46 | 0 | | | |
| 3 | 5.39 | 6.08 | 0 | | |
| 4 | 5.48 | 7.07 | 1.73 | 0 | |
| 5 | 7.28 | 8.31 | 3.46 | 3.32 | 0 |

**Slayt 10 Manhattan uzaklıkları (alt üçgen):**

| | 1 | 2 | 3 | 4 | 5 |
|---|---:|---:|---:|---:|---:|
| 1 | 0 | | | | |
| 2 | 6 | 0 | | | |
| 3 | 9 | 7 | 0 | | |
| 4 | 8 | 8 | 3 | 0 | |
| 5 | 11 | 11 | 6 | 5 | 0 |

**Sınav yöntemi:** 1) iki satırı seç; 2) her sütunun farkını bul; 3) sorudaki uzaklık formülünü uygula; 4) mesafeyi D matrisine simetrik yerleştir.

## 4. Hiyerarşik Kümeleme — En Yakın Komşu (Single Linkage, slayt 12–18)

İki küme A ve B arasındaki uzaklık:

**d(A,B)=min{d(a,b) : a∈A, b∈B}.**

Adımlar:
1. Her gözlem kendi kümesidir. Tüm ikili uzaklıkları hesapla.
2. **En küçük** uzaklık değerine sahip iki kümeyi birleştir.
3. Yeni kümeden diğer kümelere uzaklıkları, **en yakın iki elemanı** kullanarak güncelle.
4. Tek küme kalıncaya kadar yinele; birleşmeleri dendrogram'a yerleştir.

**Slayttaki birleştirme örneği (15–18):**
1. En küçük uzaklık **1.41**, gözlemler **1 ve 3** → (1,3).
2. Sonraki en küçük **2.24**, **4 ve 5** → (4,5).
3. Sonraki en küçük **2.83**, **2 ile (1,3)** → (1,2,3).
4. İki küme (1,2,3) ile (4,5) birleştirilir → (1,2,3,4,5).

**Sınav tuzağı:** Yeni kümenin uzaklığında merkez/ortalama alma; **çapraz nokta mesafelerinden minimumu** seç.

## 5. En Uzak Komşu (Complete Linkage, slayt 19–23)

İki küme A ve B arasındaki uzaklık:

**d(A,B)=max{d(a,b) : a∈A, b∈B}.**

- **Kümeler arası uzaklığı hesaplarken maksimumu** alırsın.
- **Hangi kümelerin birleşeceğini seçerken güncel matriste minimum uzaklığı** seçersin. Bu iki farklı min/max adımını karıştırma.

**Slayttaki örnek (21–23):** (1,4) ve (2,3) ikililerinin başlangıç uzaklığı 1.41; eşitlikte örnek ilk (1,4)'ü seçiyor. Sonraki adım (2,3); ardından 5, (1,4) ile birleşerek (1,4,5) olur; son olarak (1,4,5) ve (2,3) birleşir.

| Kriter | En yakın komşu | En uzak komşu |
|---|---|---|
| Kümeler arası uzaklık | **Min** çift mesafesi | **Max** çift mesafesi |
| Birleşecek küme | Güncel matriste **min** | Güncel matriste **min** |
| Hatırlama | En yakın iki eleman | En uzak iki eleman |

## 6. k-Ortalamalar / k-Means (slayt 24–29)

Önce **k küme sayısını belirle** ve ilk kümeleri / merkezleri seç.

**Küme merkezi (centroid):** Mⱼ = (1/|Cⱼ|) Σ_{x∈Cⱼ} x  (koordinatlar ayrı ayrı ortalanır).

**Küme içi kare hata:** E² = Σⱼ Σ_{x∈Cⱼ} ||x−Mⱼ||².

**Algoritma:**
1. k'yi ve ilk kümeleri seç.
2. Her kümenin merkezi M₁,…,Mₖ hesapla.
3. Her gözlemden tüm merkezlere Öklit uzaklığı hesapla.
4. Gözlemi **en yakın merkeze** ata.
5. Merkezleri ve toplam kare hatayı yeniden hesapla.
6. Küme üyelikleri değişmeyince (veya uygun durdurma koşulu sağlanınca) dur.

**Slayt 26 başlangıcı:** k=2; C1={X1,X2,X4}, C2={X3,X5}. **Slayt 28'de** yeni toplam kare hata, önceki **69.17** değerinden küçüktür; **slayt 29'da** atamalar değişmediğinden işlem durur.

**Kendi alıştırma örneğimiz (slayt verisi değil):** A=(1,1), B=(1,3), C=(7,7), D=(9,7); C1={A,B}, C2={C,D}.
- M1=((1+1)/2,(1+3)/2)=(1,2).
- M2=((7+9)/2,(7+7)/2)=(8,7).
- E² = 1+1+1+1=**4**.
- B'nin merkez uzaklıkları d(B,M1)=1, d(B,M2)=√65. Bu nedenle B C1'de kalır.

**Uyarılar:** k-Means başlangıca ve değişken ölçeğine duyarlıdır; soruda kullanılan başlangıç kümelerini değiştirme. **k** burada küme sayısıdır; **KNN'deki k** komşu sayısıdır.

## 7. Uygulama Sorularına Hazırlık (slayt 30–31)

- **Uygulama 1:** Aynı 5 gözlem için Öklit, Manhattan ve Minkowski uzaklık matrislerini hesapla.
- **Uygulama 2:** Matrisi kullanarak en yakın ve en uzak komşu ile birleştirme sırasını bul; dendrogram çiz.
- **Uygulama 3:** k=2, başlangıç C1={X1,X2}, C2={X3,X4,X5} kullanarak k-ortalamalar iterasyonlarını uygula.

## 8. Mini Deneme

1. Minkowski m=1 hangi uzaklıktır? **Cevap:** Manhattan.
2. d(A,B)=min çift mesafesi hangi bağlantı? **Cevap:** En yakın komşu.
3. Complete linkage'de yeni kümeler arasındaki uzaklık min mi max mı? **Cevap:** Max.
4. Beş gözlem için kaç benzersiz çift uzaklığı var? **Cevap:** 5×4/2=10.
5. k-Means'te her gözlem nereye atanır? **Cevap:** En yakın merkeze.
6. d((1,2),(4,6)) Öklit? **Cevap:** 5.
7. d((1,2),(4,6)) Manhattan? **Cevap:** 7.
8. Dendrogram neyi gösterir? **Cevap:** Kümelerin birleşme sırası ve uzaklık seviyeleri.

## Sınav Kontrol Listesi
- [ ] 3 uzaklık formülünü ayırt ederim.
- [ ] Simetrik mesafe matrisini oluştururum.
- [ ] Single-linkage ve complete-linkage güncellemesini yaparım.
- [ ] Birleşme sırasını ve dendrogram'ı çıkartırım.
- [ ] k-Means merkezi, atama ve kare hatayı hesaplarım.

**Kaynak ayrımı:** Uzaklık tablosu ve ilgili birleşme bilgileri ders slaytlarından; 6. bölümdeki dört noktalı basit hesaplama ve mini deneme öğretici ek alıştırmadır.