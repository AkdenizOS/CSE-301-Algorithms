# CSE 301 · 2026 güz finali için soru analizi

**Akdeniz Üniversitesi, Bilgisayar Mühendisliği · Bağımsız çalışma notu**

Denemeleri sınav koşullarında çözmek istiyorsan bu notun devamını sona bırak. Cevap anahtarı yok, ancak hangi sorunun hangi klasik problemle ilişkili olduğunu görmek çözüm fikri verebilir.

## En güçlü ipucu ne?

Hocanın Teams’teki “On DP and Greedy” duyurusunda en yüksek önceliği verdiği iş, herhangi bir alt problem için doğru matematiksel bağıntıyı kurmak. Ardından aynı bağıntıyla tabloyu doğru sırada hesaplama, elle doldurma ve greedy seçimi kanıtlama geliyor. Bu becerilerin geçmiş finallerde hangi alt sorularla ölçüldüğü görülebiliyor. Belirli bir hikâyenin yeniden çıkacağını söylemek için aynı güçte kanıt yok.

| Duyurudaki beceri | Arşivdeki karşılığı | Çalışırken kontrol et |
|---|---|---|
| Alt problemi tanımlama | 2021 S1a, 2025 S1a ve S2a | Her parametrenin kapsamı belli mi? İlk girdi hangi duruma karşılık geliyor? |
| Bottom-up algoritma | 2020 S1e, 2021 S1c, 2025 S1b | Okunan hücreler gerçekten hesaplanmış mı? |
| Tabloyu elle doldurma | 2020 vize S5, 2023–24 klasöründeki edit distance fotoğrafı, 2025 final S2b | Boş önek, sıfır kapasite ve ulaşılamayan durum ayrı mı? |
| Greedy seçimi ispatlama | 2019 final S2, 2021 S2b, 2025 S2c ve S3b | İlk seçimi içeren bir optimumun varlığı ve kalan problemin yapısı gösterildi mi? |
| Karşı örnek ve analiz | 2020 bütünleme S1c, 2021 S1b/d, 2025 S2c | Karşı örnekte aynı girdi için hem önerilen kuralın hem daha iyi çözümün değeri var mı? |

Kaynaklar [2019 derlemesi s. 2–3](../../2019-2020/exams-2019.pdf#page=2), [2020 vize s. 5](../../2020-2021/midterm.pdf#page=5), [2020 final](../../2020-2021/final.pdf), [2020 bütünleme](../../2020-2021/makeup.pdf), [2021 final](../../2021-2022/final.pdf), [Edit Distance fotoğrafı](../../2023-2024/makeup-2.jpg) ve [2025 final](../../2025-2026/AlgoFinal2025.pdf).

## Örnek vize, iptal edilen vizeyi ne kadar haber verdi?

İki örnekten [açık uçlu kitapçık](../sample-midterm.pdf) ile [bölümlü Form A](../sample-midterm-form-a.pdf) farklı düzenlerde. İptal edilen [A formu](../cancelled-midterm/form-a.pdf) ve [diğer üç form](../cancelled-midterm/README.md) ikinci düzeni izliyor. Bunlar aynı sınavın dört varyantı. Yeniden yapılan kâğıt sınavının benzer olduğu bilgisi öğrencinin gözlemine dayanıyor. Gerçek kâğıdın puan dağılımı elimizde yok.

| Bölüm | Örnek Form A | İptal edilen Form A | Denemeye yansıması |
|---|---|---|---|
| A | 30 puan, 10 test | 25 puan, 5 test | Kısa bir girdi ya da kod verip tek sonuç seçtirme |
| B | 15 puan, 5 önerme | 15 puan, 3 önerme | Kararı bir cümleyle savunma |
| C | 15 puan, 3 hesap | 15 puan, tek çok adımlı hesap | Ara hücrelerden eksik bilgiyi çıkarma ve tabloyu tamamlama |
| D | 25 puan, Partition/QuickSort ve altın torbaları | 30 puan, Partition/QuickSelect ve çift sayma | Tanıdık kodu takip etme ve bağımsız algoritma tasarlama |
| E | 15 puan, pivot seçimi ve alt sınırlar | 15 puan, hatalı kodu düzeltme ve doğruluk | Yanlış kuralı teşhis etme, düzeltme ve ispat |

Örnek kitapçıkta C2, iptal edilen sınavda C1 aynı yöntem kısıtını taşıyor. Master teoremi kullanmadan özyineleme ağacı çiziliyor. D1’de Partition korunurken onun üzerine kurulan algoritma değişiyor. Bu nedenle **bölümün ölçtüğü beceriyi koruyup problemi değiştirmek** makul bir prova. Final için paylaşılan iki belge geçmiş yıllara ait. Yeni biçimi gösteren bir final örneği bulunmadığından tek formata güvenmek riskli.

## Aynı görünen soruları ayıran koşullar

| Aile | Metindeki belirleyici ayrım | Neyi değiştiriyor? |
|---|---|---|
| 0/1 Knapsack | Her nesne tek ve bölünemez | Bir nesne seçildiğinde tekrar kullanılmasını engellemek gerekir. |
| Unbounded Knapsack | Her türden tekrar alınabilir | Kalan kapasite aynı türlere yeniden açılabilir. |
| Bounded Knapsack | Bir türün stok sayısı sınırlı | Ne kadar stok kullanıldığını karar sırasında hesaba katmak gerekir. |
| Fractional Knapsack | Bir parçanın değeri miktarla orantılı | Daha küçük bir miktarın takası mümkün olur. Bu gerekçe bütün nesnelere doğrudan taşınamaz. |
| Exact fill | Kapasitenin tamamı dolmalı | Değeri sıfır olan uygulanabilir çözüm ile imkânsız durum ayrılır. Bu koşul stok kuralından bağımsızdır. |
| Subset Sum | Boyutlar aynı zamanda hedefi belirliyor | Hedefe tam erişim ile hedefi aşmadan ulaşılabilecek en büyük toplam farklı sorulardır. |
| Çift kapasite | İki ayrı kutu, aynı nesne iki kez taşınamaz | Tek toplam kapasite iki kutunun ayrı ayrı sığma koşulunu kaybeder. |
| Etkinlik seçimi | Hedef etkinlik sayısı mı, farklı kazançların toplamı mı? | Aynı zaman aralıklarında hedef değişince greedy ispatı yeniden sınanır. |
| İş sıralama | Birim süre ve son tarih mi, farklı süre ve bekleme maliyeti mi? | İki problem de scheduling adını taşır, ancak amaç fonksiyonları farklıdır. |
| Birleştirme | Herhangi iki parça mı, yalnız komşular mı? | Aynı toplama maliyeti farklı yasal işlem kümeleri doğurur. |
| Dizi ve ağaç DP’si | Karar hangi komşuları kısıtlıyor? | Önek sınırı, aralık uçları veya ebeveynin durumu alt problemin bilgisini değiştirir. |
| En kısa yol | En çok k kenar mı, tam k kenar mı? | Fazladan bir adım kullanmadan mevcut sonucu koruyup koruyamayacağını belirler. |

## Ders belgeleri neyi destekliyor?

- [Stanford Lecture 13, s. 2–7](../../../resources/cs161/lecture-13/notes.pdf#page=2) LCS, sınırsız ve 0/1 Knapsack ile ağaç üzerinde bağımsız küme konularını birlikte işliyor. [Concept Check, s. 1](../../../resources/cs161/lecture-13/concept-check-solved.pdf) eksik LCS hücrelerinden karakter ilişkilerini çıkarmayı soruyor.
- [Lecture 14, s. 1, 3 ve 4](../../../resources/cs161/lecture-14/notes.pdf) etkinlik seçimi, ağırlıklı bitiş süresi ve kodlama problemlerini kapsıyor. [Bilkent CS473 Lecture 11, s. 24–36](https://cs.bilkent.edu.tr/~reha/473/UD/11-GreedyAlgorithms-UD.pdf#page=24) bölünebilir ve 0/1 seçeneklerini karşılaştırıyor.
- [DP slaytları, s. 8 ve 63](../../../resources/2026-2027-fall/10-DynamicProgramming-UD.pdf#page=8) matris zinciri ve LCS içeriyor. [Ek örneklerde, s. 3 ve 20](../../../resources/2025-2026-fall/slides/dp_examples.pdf#page=3) Subset Sum ve Optimal BST var. Her başlığı üç sınava da sıkıştırmadım.
- [Lecture 12, s. 1–4](../../../resources/cs161/lecture-12/notes.pdf) ile [Lecture 15, s. 2–7](../../../resources/cs161/lecture-15/notes.pdf#page=2) graf soruları için dayanak sağlıyor. 8 Aralık bonus quiz duyurusu 13–15’in işlendiğine işaret ediyor. Quiz kapsamı finalde çıkacağı veya çıkmayacağı anlamına gelmiyor.
- Teams’te Lecture 1–7 açıkça kapsam dışında. 2024 önizlemesinin ilk sorusu ile 2025 S4’teki aynı elemanlar ve SlowSort tekrarı buna rağmen denemelere taşınmadı. DP algoritmasının süresini hesaplamak ise ayrıca istenen bir beceri. Lecture 16–18 için eldeki duyurularda açık teyit bulunmadığından bu denemelere eklemedim.

## Webdeki eşleşmelerin gücü

**Aynı sayısal örnekler.** 2021 final S1’deki iki fiyat dizisi [Rod Cutting](https://www.geeksforgeeks.org/c/c-program-for-cutting-a-rod-dp-13/) örneğiyle örtüşüyor. S2’deki beş işin tamamının son tarih ve kâr çiftleri de [Job Sequencing, PDF s. 24](https://media.geeksforgeeks.org/courses/syllabus/ea86618d44c67595e99421b0420eede9.pdf#page=24) ile eşleşiyor. Sıralama örneğinde ilk iki iş farklı sırada yazılmış. Bu izler örneklerin yaygın olduğunu gösterir. Hocanın kullandığı siteyi veya aktarım yönünü belirlemeye yetmez.

**Aynı matematiksel yapı.** 2025 S1’de sabit yol masrafı düşüldükten sonra [CSES Book Shop](https://cses.fi/problemset/task/1158/) ile aynı seçim problemi kalıyor. 2025 S2’de [Two City Scheduling](https://leetcode.com/problems/two-city-scheduling/) ile aynı eşit kota koşulu var. Faydayı en büyük yapma hedefi, her atamanın faydasını ortak bir sabitten çıkarınca maliyeti en küçük yapma biçimine dönüşüyor. 2023–24 [Einstein sorusu](../../2023-2024/final-WhatsApp%20Image%202024-01-19%20at%2022.11.36.jpeg) ile [Solving Questions With Brainpower](https://leetcode.com/problems/solving-questions-with-brainpower/) arasında da kazanım ve zorunlu atlama kuralı ortak. Bunlar birebir metin eşleşmeleri değil.

**Yeni soruların akrabaları.** Zaman aralığı ve kazanç için [CSES Projects](https://cses.fi/problemset/task/1140/), yan yana birleştirme için [AtCoder Slimes](https://atcoder.jp/contests/dp/tasks/dp_n?lang=en) ek alıştırma olarak kullanılabilir. Denemelerin bağlamları, verileri, alt soruları ve puanları bu çalışma için düzenlendi.

## Denemelerin birbirinden farkı

| Kitapçık | Puan dağılımı | Kullanım |
|---|---|---|
| Mixed | 25 + 15 + 15 + 30 + 15 | Bu yılki vize biçimi. Kısa sorular, gerekçe, tablo, kod ve ispat arasında geçiş. |
| Classic | 25 + 35 + 25 + 15 | Dört açık uçlu soru. Bir problemin hedefi değiştiğinde yöntemin de değişip değişmediğini savunma. |
| Hybrid | 20 + 25 + 30 + 25 | Kısa graf ve hashing soruları ile uzun DP ve greedy tasarımlarının birlikte sorulması. |

Süreler ve 100 puanlık ölçek deneme tercihidir. Gerçek sınav için olasılık yüzdesi hesaplayacak kadar bağımsız gözlem yok. İlk denemeden sonra yanlışları “durum tanımı, geçiş, tablo sırası, ispat, karmaşıklık” diye ayır. İkinci denemede aynı hatanın başka bir hikâyede tekrarlanıp tekrarlanmadığını kontrol et.
