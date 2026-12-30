# CHEAT SHEET 09 — NAIVE BAYES, ÖNSEL OLASILIK VE BAYES AĞLARI

**Kaynak:** NaiveBayes(2).pdf — 8. Bölüm, 44 slayt.
**Kapsam:** Koşullu olasılık, Bayes teoremi, prior/posterior, Naive Bayes, MAP, sıfır değer sorunu, sayısal nitelikler, Bayes ağları ve örnekler.

## 1. Genel Harita

**Koşullu olasılık → Bayes teoremi → Naive Bayes sınıflandırması → MAP kararı → Bayes ağları.**

- **Sınıflandırma (classification):** Etiketli örneklerden öğrenme → **denetimli**.
- **Cᵢ:** Olası hedef sınıf (EVET / HAYIR).
- **X=(x₁,…,xₙ):** Yeni örneğin nitelikleri.
- **Önsel olasılık (prior): P(Cᵢ)** — yeni örneğin niteliklerini görmeden sınıf oranı.
- **Olabilirlik (likelihood): P(X|Cᵢ)** — o sınıf verildiğinde X'in görülme olasılığı.
- **Sonrasal olasılık (posterior): P(Cᵢ|X)** — X'i gördükten sonra sınıf olasılığı.
- **Kanıt / evidence: P(X)** — tüm sınıflar için ortak payda.

**Terminolojiye dikkat:** Likelihood P(X|C) ile posterior P(C|X) **aynı şey değildir**.

## 2. Koşullu Olasılık (8.1; slayt 3–4)

**P(B|A)=P(A∩B)/P(A)** (P(A)>0).

- **Birlikte olma:** P(A∩B)=P(A)P(B|A)=P(B)P(A|B).
- Eğer A ve B bağımsızsa P(A∩B)=P(A)P(B).
- **Bağdaşmaz:** A∩B=∅; bağımsızlıkla karıştırma.

**Ek örnek:** 20 kaydın 8'i kadın, bunların 6'sı başarılı: P(Başarılı|Kadın)=6/8=0.75. Payda **koşulun** gerçekleştiği örnek sayısıdır.

## 3. Bayes Teoremi (8.2; slayt 5–8)

**P(Cᵢ|X) = [P(X|Cᵢ) P(Cᵢ)] / P(X)**.

Birbirini dışlayan ve tüm olasılıkları kapsayan C₁,…,Cₘ sınıfları için:

**P(X)=Σⱼ P(X|Cⱼ) P(Cⱼ)**.

**Adımlar:** sınıfları belirle → prior'ları bul → likelihood'ları hesapla → her sınıfın payını bul → gerekiyorsa tüm payların toplamına böl.

**Ek örnek:** P(C1)=0.6, P(C2)=0.4, P(X|C1)=0.2, P(X|C2)=0.5:
- C1 pay = 0.2×0.6=0.12.
- C2 pay = 0.5×0.4=0.20.
- P(X)=0.32.
- P(C1|X)=0.375; P(C2|X)=0.625 → **C2**.

## 4. Sade / Naive Bayes ve MAP (8.3.1; slayt 9–13)

**Varsayım:** Nitelikler, sınıf bilindiğinde **koşullu bağımsız** kabul edilir:

P(X|Cᵢ) ≈ Πₖ P(xₖ|Cᵢ).

**MAP (Maximum A Posteriori) sınıf seçimi:**

**C_MAP=argmaxᵢ [P(Cᵢ) Πₖ P(xₖ|Cᵢ)].**

P(X) tüm sınıflarda aynı olduğundan **yalnız hangi sınıf kazanacaksa** ortak paydayı hesaplamak gerekmez. Ancak gerçekten **posterior olasılık** isteniyorsa sonuçları normalize et.

**Soruda nasıl çözeriz?**
1. Hedef sınıflardaki EVET/HAYIR toplamını say.
2. P(EVET), P(HAYIR) = sınıf sayısı / tüm kayıt sayısı (**prior**).
3. Test örneğinin her özellik değeri için, **her sınıf içindeki** sıklığı say.
4. Bu koşullu olasılıkları kendi sınıf prior'uyla çarp.
5. En büyük skor hangi sınıftaysa onu seç.

## 5. Uygulama 1 — Dersin 8 Kayıtlık Tablosu (slayt 14–17)

| Başvuru | Eğitim | Yaş | Cinsiyet | Kabul |
|---|---|---|---|---|
| 1 | ORTA | YAŞLI | ERKEK | EVET |
| 2 | İLK | GENÇ | ERKEK | HAYIR |
| 3 | YÜKSEK | ORTA | KADIN | HAYIR |
| 4 | ORTA | ORTA | ERKEK | EVET |
| 5 | İLK | ORTA | ERKEK | EVET |
| 6 | YÜKSEK | YAŞLI | KADIN | EVET |
| 7 | İLK | GENÇ | KADIN | HAYIR |
| 8 | ORTA | ORTA | KADIN | EVET |

**Yeni X:** EĞİTİM=YÜKSEK, YAŞ=ORTA, CİNSİYET=KADIN. **KABUL=?**

**Prior:** P(EVET)=5/8; P(HAYIR)=3/8.

| Koşullu olasılık | EVET (5 kayıt) | HAYIR (3 kayıt) |
|---|---:|---:|
| P(YÜKSEK|sınıf) | 1/5 | 1/3 |
| P(ORTA yaş|sınıf) | 3/5 | 1/3 |
| P(KADIN|sınıf) | 2/5 | 2/3 |

**EVET skoru** = (1/5)(3/5)(2/5)(5/8) = **0.0300**.

**HAYIR skoru** = (1/3)(1/3)(2/3)(3/8) = **1/36 ≈ 0.02778**.

**MAP kararı: EVET** (0.0300 > 0.02778). Slayt HAYIR skorunu 0.027 olarak yazıyor; hesaplanan kesin kesir 1/36'dır.

**Posterior istenirse (ek hesap):** P(EVET|X)=0.0300/(0.0300+1/36)≈**0.5192** ve P(HAYIR|X)≈**0.4808**. **0.0300, normalize edilmiş posterior değildir**; karşılaştırma skorudur.

## 6. Sıfır Değer Sorunu (8.3.2; slayt 18–19)

Bir koşullu olasılık **0** olursa çarpımın tümü **0** olur. Slayttaki düzeltme:

**P_düzeltilmiş = (n + k p)/(d + k)**

- **n:** İlgili nitelik değerinin o sınıftaki görülme sayısı.
- **d:** O sınıftaki toplam gözlem sayısı.
- **k:** Düzeltme gücü; slayt örneğinde k=1.
- **p:** İlgili değere verilen ön olasılık; iki olası değer için slayt örneğinde p=1/2.

**Örnek:** n=0, d=3, k=1, p=0.5 ⇒ (0+0.5)/(3+1)=**0.125**; artık sıfır değil.

**Slayt notu:** Öğretmenin kullandığı **(n+kp)/(d+k)** gösterimini ezberle. Literatürde çok görülen Laplace additive smoothing **(n+1)/(d+V)** ayrı bir özel uygulamadır; soruda hangi formül verildiyse onu kullan.

## 7. Sayısal / Sürekli Özellikler (8.3.3; slayt 20–25)

Sürekli sayısal özellik (örneğin YAŞ=44) için slayt **normal dağılım (Gaussian)** varsayıyor.

**f(x|C)= [1/(√(2π) σ_C)] exp{−(x−μ_C)²/(2σ_C²)}**

- **μ_C:** İlgili sınıftaki sayısal değerlerin ortalaması.
- **σ_C:** İlgili sınıfın standart sapması.
- **x:** Sınıflandırılacak yeni sayısal değer.
- **exp:** Üstel fonksiyon e^t.

**Dersin Uygulama 2'si:** X=(EĞİTİM=YÜKSEK, YAŞ=44, CİNSİYET=KADIN). Slayt şu sayıları veriyor:
- EVET: μ₁=48.4, σ₁=10.62.
- HAYIR: μ₂=26.66, σ₂=9.86.

Her sınıf için f(44|C) hesapla; ardından Eğitim ve Cinsiyet olasılıkları ve prior ile çarp. Slaytın karar sonucu **EVET**'tir. **Sayısal veride** tek tek 44 yaş sayımı yapma; derste kullanılan Gaussian yoğunluğunu uygula.

## 8. Bayes Ağları (8.4; slayt 26–40)

**Bayes ağı (Bayesian Network):** Yönlü çevrimsiz grafik (DAG); düğümler değişken, oklar koşullu bağımlılık yapısını gösterir.

**Birleşik olasılığın çarpanlara ayrılması:**

**P(X₁,…,Xₙ)=Πᵢ P(Xᵢ | Parents(Xᵢ)).**

**Slayt Uygulama 3:** RADYASYON (R), SİGARA (S), KANSER (K), RÖNTGEN ve NEFES düğümleri ile kanserle ilişkili koşullu olasılıklar; önce ağı ve koşullu olasılık tablolarını oku.

**Kural:** P(B|A) hesaplanacaksa yönü asla ters okuma. Tüm düğümler için olasılık istendiğinde grafikteki ebeveyn koşullarına bağlı çarpımları yaz. Gerekiyorsa görünmeyen değişkenler üzerinden **toplama/marjinalleştirme** yap.

**Çalışma yöntemi:**
1. Okları incele; her düğümün ebeveynlerini belirle.
2. Ortak olasılık için her düğümün koşullu olasılık faktörünü yaz.
3. İstenen olay değerlerini faktörlerde yerine koy.
4. Gözlenmeyen durumları gerektiğinde topla.
5. Koşullu olasılık için uygun P(A∩B)/P(B) oranını kur.
6. Sınıf karşılaştırılıyorsa MAP kullan.

## 9. Hangi Soruda Hangi Formül?

| Soru ipucu | Formül |
|---|---|
| "A olduğu biliniyor, B olasılığı?" | P(B|A) |
| "Önsel / prior?" | P(C)=n(C)/N |
| "Sonrasal / posterior?" | P(C|X)=P(X|C)P(C)/P(X) |
| "Hangi sınıf?" | argmax prior × likelihood |
| "Birden çok koşullu bağımsız özellik?" | Naive Bayes çarpımı |
| "Sıfır sıklık?" | Slayttaki smoothing |
| "Yaş=44 gibi sürekli değer?" | Gaussian yoğunluk |
| "Düğümler ve oklar?" | Bayes ağı, ebeveyn faktörleri |

## 10. Mini Deneme

1. 12 EVET, 8 HAYIR → P(EVET)? **12/20=0.6**.
2. 12 EVET'in 9'u kadın → P(KADIN|EVET)? **9/12=0.75**.
3. P(EVET|KADIN) ile P(KADIN|EVET) eşit mi? **Genellikle hayır.**
4. MAP skoru 0.12 ve 0.21 → karar? **İkinci sınıf**.
5. 0.12 ve 0.21'in posterior'ları? **0.12/0.33≈0.3636; 0.21/0.33≈0.6364.**
6. Naive Bayes'in "naive" varsayımı? **Sınıf verilince özelliklerin koşullu bağımsızlığı**.
7. Bir nitelik için n=0, d=4, k=1, p=0.5 → düzeltme? **0.5/5=0.1**.
8. Bayes ağında ortak dağılım neye ayrılır? **Her düğümün ebeveynlerine koşullu faktörlerin çarpımına**.

**Kaynak ayrımı:** Dersin 8 kayıtlık tablosu, MAP ve smoothing formülü ile Gaussian parametreleri PDF'dendir. Olasılıkların normalizasyonu, ilkeler için açıklayıcı ek örnekler ve mini deneme öğrenme amaçlı eklenmiştir.