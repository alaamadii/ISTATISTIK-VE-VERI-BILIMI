# CHEAT SHEET 10 — AYKIRI DEĞER HESAPLAMA (IQR / BOXPLOT)

**Kaynak durumu:** Bu konunun özgün slaytı bu oturumda ekli **değil**. Bu dosya, daha önce derste çalışılan IQR/çeyreklik uygulamalarını temel alan **ek sınav çalışma notudur**; eklideki Kümeleme / Naive Bayes / Birliktelik slaytlarından doğrudan bir aktarım değildir.

## 1. Kavram ve Sıra

**Aykırı değer (outlier):** Veri dağılımının genelinden çok uzakta görünen değer.

Sıralı veri → **Q1**, **Q2 (medyan)**, **Q3** → **IQR** → **Alt sınır**, **Üst sınır** → Aykırı gözlemleri belirle.

## 2. Sınav Formülleri (Tukey 1.5×IQR Kuralı)

**IQR = Q3 − Q1**

**Alt Sınır (Lower Fence) = Q1 − 1.5 × IQR**

**Üst Sınır (Upper Fence) = Q3 + 1.5 × IQR**

**Karar:**
- x < Alt Sınır → aykırı değer.
- x > Üst Sınır → aykırı değer.
- Alt Sınır ≤ x ≤ Üst Sınır → bu ölçüte göre aykırı değil.
- **Eşik üzerindeki/eşikteki değer:** İfadede sıkı eşitsizlik kullanılıyorsa sınırın kendisi aykırı değildir.

**Terimler:** Alt sınır / alt çit = lower fence; üst sınır / üst çit = upper fence; **çeyrekler arası açıklık = IQR**.

## 3. Q1, Q2, Q3 Nasıl Bulunur?

1. Sayıları **küçükten büyüğe sırala**.
2. **Q2** = medyan: n tekse ortadaki, n çiftse ortadaki ikisinin ortalaması.
3. **Bu çalışma notundaki yöntem:** n tekse medyanı dışarıda bırakıp alt yarının medyanını Q1, üst yarının medyanını Q3 al; n çiftse veriyi iki eşit yarıya böl.
4. **Dikkat:** Quartile hesaplamasında farklı ders/hesap makinesi/yazılım yöntemleri vardır. Hocanın soruda kullandığı yöntemi öncelikli kabul et.

## 4. Baştan Sona Çözülmüş Örnek

**Örnek:** 2, 4, 5, 7, 9, 11, 14, 16, 40 (n=9; sıralı).

- Q2 = 5. değer = **9**.
- Alt yarı = {2,4,5,7} → Q1=(4+5)/2=**4.5**.
- Üst yarı = {11,14,16,40} → Q3=(14+16)/2=**15**.
- IQR=15−4.5=**10.5**.
- Alt sınır=4.5−1.5(10.5)=**−11.25**.
- Üst sınır=15+1.5(10.5)=**30.75**.
- 40 > 30.75 olduğundan **40 aykırı değerdir**.

**Sonuç:** 40 bir uç gözlemdir; **otomatik silinmesi gerekmez**. Önce veri hatası olup olmadığı ve uygulama bağlamı incelenir.

## 5. Boxplot (Kutu Grafiği)

- Kutu Q1 ile Q3 arasında.
- Ortadaki çizgi Q2 (medyan).
- Bıyıklar genellikle 1.5×IQR sınırları içinde kalan en küçük/en büyük gözleme uzanır; **sınır çizgisi ile bıyığın ucu aynı olmak zorunda değildir**.
- Sınırların dışındaki değerler ayrı nokta olarak işaretlenebilir.

## 6. Z-Score İle Karıştırma

**Z=(x−ortalama)/standart sapma**.

| IQR yöntemi | Z-score yöntemi |
|---|---|
| Q1 ve Q3 temelli | Ortalama ve standart sapma temelli |
| Çarpan: 1.5 | Eşik soruda verilir; pratikte \|Z\|>3 sık kullanılır |
| Uç değerlere görece daha dayanıklı | Uç değerler ortalama ve standart sapmayı etkiler |

**Önemli:** \|Z\|>3 evrensel zorunlu kural değildir; verilen sınırı uygula. IQR'nin alt ve üst sınırları ortalama ±1.5σ değildir.

## 7. Sınavda En Sık Hatalar

1. Verileri sıralamadan Q1/Q3 aramak.
2. Q1 ile Q3'ü karıştırmak.
3. IQR'yi Q1+Q3 yapmak (doğrusu **Q3−Q1**).
4. Alt/üst sınırı medyan üzerinden hesaplamak (doğrusu Q1 ve Q3).
5. 1.5 katsayısını unutmak.
6. 40 büyüktür diye doğrudan aykırı saymak (önce üst sınırı hesapla).
7. Quartile yöntemi açıkça verilmişken başka yönteme geçmek.

## 8. Uygulama 2 (Çift Sayıda Veri)

**Veri:** 1, 2, 4, 5, 7, 9, 11, 30 (n=8).

- Q2=(5+7)/2=**6**.
- Alt yarı {1,2,4,5}: Q1=(2+4)/2=**3**.
- Üst yarı {7,9,11,30}: Q3=(9+11)/2=**10**.
- IQR=10−3=**7**.
- Alt sınır=3−1.5(7)=**−7.5**.
- Üst sınır=10+1.5(7)=**20.5**.
- **30 >20.5 → aykırı**.

## 9. Mini Deneme

1. Q1=5 ve Q3=14 ise IQR? **9**.
2. Aynı durumda alt sınır? **5−13.5=−8.5**.
3. Aynı durumda üst sınır? **14+13.5=27.5**.
4. 40 aykırı mı? **Evet, 40>27.5**.
5. IQR=0 iken sınırlar? **Her ikisi de Q1=Q3**; verilerin bağlamını dikkatle yorumla.
6. Q1=3, Q2=9, Q3=15 → IQR? **12**; alt=**−15**, üst=**33**.
7. Veriler 2,4,6,8,10 ise Q2? **6**.
8. x=Üst Sınır ise aykırı mı? **Bu kurala göre hayır**.

## 10. Hızlı Ezber

**Sırala → Q1, Q2, Q3 → IQR=Q3−Q1 → Alt=Q1−1.5IQR → Üst=Q3+1.5IQR → dışarıdakileri işaretle.**

- [ ] Tek/çift n için medyanı bulurum.
- [ ] Q1 ve Q3'ü soruda kullanılan yönteme göre bulurum.
- [ ] IQR ve alt/üst sınırları hesaplarım.
- [ ] Outlier ile veri hatasını aynı şey sanmam.
- [ ] IQR ve Z-score yöntemlerini ayırt ederim.

**Kaynak notu:** Yukarıdaki örneklerin tümü açıklayıcı çalışma örnekleridir; ders slaytlarından alınmış olduğu iddia edilmez.