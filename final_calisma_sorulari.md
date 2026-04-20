# Derin Öğrenme ve CNN Çalışma Soruları (Final Hazırlık)

Bu belge, Evrişimli Sinir Ağları (CNN) ve derin öğrenme temel kavramları üzerine hazırlanmış çalışma sorularını ve detaylı çözüm anahtarını içermektedir.

---

### **Soru 1: Katman Boyutu Hesaplama**
Geliştirdiğiniz bir Evrişimli Sinir Ağı (CNN) modelinin ilk katmanına $64 \times 64$ boyutlarında renkli (RGB - 3 kanallı) bir resim verilmektedir. Bu katmanda $5 \times 5$ boyutunda, $stride$ (adım) değeri 2 ve $padding$ (dolgu) değeri 1 olan filtreler kullanılmaktadır. Bu evrişim işleminden çıkacak olan yeni özellik haritasının (feature map) uzamsal boyutu (en x boy) ne olur? Formülü yazarak adım adım hesaplayınız.

**Çözüm:**
*   **Formül:** $O = \frac{W - K + 2P}{S} + 1$
    *   $W$ (Girdi Boyutu) = 64
    *   $K$ (Filtre/Kernel Boyutu) = 5
    *   $P$ (Padding) = 1
    *   $S$ (Stride) = 2
*   **Hesaplama:** 
    $O = \frac{64 - 5 + 2(1)}{2} + 1$
    $O = \frac{59 + 2}{2} + 1 = \frac{61}{2} + 1 = 30.5 + 1 = 31.5$
*   **Sonuç:** Çıkan sonuç ondalıklı (31.5) olduğu için bu konfigürasyon geçersizdir. Filtre görüntüye tam oturmaz ve ağ hata verir.

---

### **Soru 2: LeNet-5 Asimetrik Bağlantı Yapısı**
LeNet-5 mimarisinde S2 (Havuzlama) katmanından C3 (Evrişim) katmanına geçilirken, C3'teki 16 filtrenin hepsi S2'den gelen 6 özellik haritasına doğrudan tam bağlantı (full connection) yapmaz. Bunun yerine asimetrik bir bağlantı tablosu kullanılır. Bu özel tasarım tercihinin arkasında yatan iki temel nedeni açıklayınız.

**Çözüm:**
1.  **İşlem Yükünü (Parametre Sayısını) Azaltmak:** 16 filtrenin tamamı 6 haritaya bağlansaydı parametre sayısı çok daha fazla olacaktı. Bu asimetrik tasarımla parametre sayısı 1516'ya düşürülerek hesaplama verimliliği sağlanmıştır.
2.  **Simetriyi Kırmak (Farklı Özellikler Öğrenmek):** Her filtrenin sadece belirli harita gruplarına (3'lü veya 4'lü gruplar gibi) bağlanması, filtrelerin birbirinin aynısı olan özellikleri öğrenmesini engeller. Bu durum ağı, görüntüdeki farklı desen kombinasyonlarını öğrenmeye zorlar.

---

### **Soru 3: Karmaşıklık Matrisi (Confusion Matrix) Analizi**
Kanseri teşhis etmek için geliştirilmiş bir derin öğrenme modelinin karmaşıklık matrisinde şu değerler elde edilmiştir: $TP = 45$, $TN = 90$, $FP = 15$, $FN = 5$.

**a) Modelin Kesinlik (Precision) ve Duyarlılık (Recall) değerlerini hesaplayınız.**
**b) Tıbbi bir teşhis probleminde bu iki metrikten hangisinin daha kritik olduğunu nedenleriyle açıklayınız.**

**Çözüm:**
*   **a) Hesaplamalar:**
    *   **Precision (Kesinlik):** $TP / (TP + FP) = 45 / (45 + 15) = 45 / 60 = \mathbf{0.75 \text{ (\%75)}}$
    *   **Recall (Duyarlılık):** $TP / (TP + FN) = 45 / (45 + 5) = 45 / 50 = \mathbf{0.90 \text{ (\%90)}}$
*   **b) Yorum:** Kanser gibi tıbbi teşhislerde **Recall (Duyarlılık)** daha kritiktir. Çünkü hasta birini "sağlıklı" sanıp eve göndermek (False Negative), sağlıklı birine yanlışlıkla "hasta" demekten (False Positive) çok daha hayati risk taşır. Recall, kaçırılan hastaları (FN) minimize etmeye odaklanır.

---

### **Soru 4: Maksimum Havuzlama (Max Pooling) Etkileri**
Derin öğrenme mimarilerinde sıklıkla kullanılan Maksimum Havuzlama (Max Pooling) katmanının model üzerindeki matematiksel ve mimari etkileri nelerdir? Görüntünün boyutunu düşürmesinin (downsampling) ağın ilerleyen katmanlarına sağladığı "Görüş Alanı (Receptive Field)" avantajını açıklayınız.

**Çözüm:**
*   **Etkisi:** Görüntü matrisini (genellikle $2 \times 2$ havuzlarla) sıkıştırarak boyutunu küçültür. Bu, ağdaki hesaplama maliyetini, bellek kullanımını ve parametre ihtiyacını önemli ölçüde azaltır.
*   **Receptive Field Avantajı:** Boyut küçüldüğü için, sonraki katmanlarda uygulanan sabit boyutlu bir filtre (örn: $5 \times 5$), orijinal görüntünün çok daha büyük bir alanını kapsamaya başlar. Bu sayede ağ, yerel piksellerden ziyade nesnenin bütününe dair "büyük resmi" daha iyi kavrar.

---

### **Soru 5: Aşırı Öğrenme (Overfitting)**
Bir modelin eğitimi sırasında 15. epoch'tan itibaren Eğitim Hatası (Training Loss) sıfıra doğru düşmeye devam ederken, Validation Loss sürekli olarak artmaya başlamıştır. Bu problemin literatürdeki adı nedir? Çözüm için uygulanabilecek iki teknik yazınız.

**Çözüm:**
*   **Adı:** Overfitting (Aşırı Öğrenme).
*   **Çözüm Teknikleri:** 
    1.  **Dropout:** Eğitim sırasında bazı nöronları rastgele devre dışı bırakarak ağın belirli yolları ezberlemesini önlemek.
    2.  **Early Stopping (Erken Durdurma):** Doğrulama hatasının artmaya başladığı noktada eğitimi sonlandırmak.
    3.  **Data Augmentation:** Veri setini çeşitli manipülasyonlarla (çevirme, kırpma vb.) zenginleştirerek çeşitliliği artırmak.

---

### **Soru 6: Eğitilebilir Parametre Hesaplama**
Bir CNN modelinin evrişim katmanına, bir önceki katmandan $28 \times 28$ boyutlarında 6 adet özellik haritası gelmektedir. Bu katmanda $5 \times 5$ boyutunda 16 adet yeni filtre uygulanacaktır. Bu katmandaki "Eğitilebilir Toplam Parametre" sayısını bias'ı da dahil ederek hesaplayınız.

**Çözüm:**
*   **Formül:** $(\text{Filtre Genişliği} \times \text{Filtre Yüksekliği} \times \text{Girdi Kanal Sayısı} + \text{Bias}) \times \text{Filtre Sayısı}$
*   **Hesaplama:** $(5 \times 5 \times 6 + 1) \times 16$
*   **Adımlar:** $(150 + 1) \times 16 = 151 \times 16 = \mathbf{2416}$

---

### **Soru 7: CNN vs MLP**
Görüntü işleme görevlerinde neden MLP yerine CNN kullanılır? "Parametre sayısı" ve "yapısal ön bilgi (structural prior)" kavramlarını kullanarak açıklayınız.

**Çözüm:**
*   **Parametre Sayısı:** MLP'de her nöron her piksele bağlandığı için parametre sayısı hızla milyonlara ulaşır ve overfitting'e yol açar. CNN'de ise **Ağırlık Paylaşımı** ile aynı filtre tüm resimde gezdirilir, bu da parametre sayısını çok daha düşük tutar.
*   **Yapısal Ön Bilgi:** Görüntülerde piksel komşulukları (kenar, köşe) önemlidir. MLP pikselleri tek boyutlu bir vektöre indirgeyerek bu mekansal bilgiyi bozar. CNN ise piksellerin uzamsal yapısını korur ve özellikleri bu yapı dahilinde yakalar.

---

### **Soru 8: Batch ve Epoch Hesaplamaları**
10.000 fotoğraflık bir veri setinde Batch Size: 50 ve Epoch Sayısı: 20'dir.
**a) 1 Epoch tamamlandığında kaç batch işlenmiş olur?**
**b) Tüm eğitim bittiğinde ağırlıklar toplam kaç kez güncellenmiş olur?**

**Çözüm:**
*   **a) 1 Epoch:** $10.000 / 50 = \mathbf{200}$ batch.
*   **b) Toplam Güncelleme:** Ağırlıklar her batch sonunda güncellenir. $200 \times 20 = \mathbf{4000}$ kez güncelleme yapılır.

---

### **Soru 9: Hata Metrikleri ve Aykırı Değerler (MSE vs MAE)**
Ev fiyatı tahmin modelinizde birkaç lüks ev için çok uçuk (aykırı) tahminler yapılmıştır. MSE mi yoksa MAE mi bu hatalardan daha fazla etkilenir?

**Çözüm:**
*   **Cevap:** **MSE (Mean Squared Error)** çok daha fazla etkilenir.
*   **Neden:** MSE formülünde hataların karesi alınır: $(y - \hat{y})^2$. Büyük bir sapmanın karesi çok daha devasa bir sonuç ürettiği için MSE bu hataları katlayarak cezalandırır ve dramatik şekilde yükselir.

---

### **Soru 10: Softmax Aktivasyon Fonksiyonu**
Çok sınıflı sınıflandırma ağlarının son katmanında neden Softmax kullanılır? Etkisini açıklayınız.

**Çözüm:**
*   **Amaç:** Ağın ürettiği ham değerleri (logits), toplamları 1.0 (yani \%100) olan olasılıksal bir dağılıma dönüştürür.
*   **Etkisi:** Bu sayede sonuçlar "Bu görsel %92 ihtimalle kedi, %6 ihtimalle köpek" gibi istatistiksel olarak yorumlanabilir hale gelir ve en yüksek olasılığa sahip sınıf kolayca seçilebilir.

---
---

# Analitik ve İleri Seviye Çalışma Soruları (Bölüm 2)

Bu bölümde, CNN mimarilerinin derinlemesine analizi, parametre verimliliği ve eğitim dinamikleri üzerine odaklanılmış daha karmaşık sorular yer almaktadır.

---

### **Soru 11: Mimari Boyut Analizi (AlexNet Örneği)**
AlexNet mimarisinin ilk katmanlarına benzer bir yapı tasarlıyorsunuz. Ağa verilen girdi $227 \times 227 \times 3$ boyutlarında bir RGB görüntüdür.
*   **1. Katman (Conv):** Filtre boyutu $11 \times 11$, stride $4$, padding $0$, filtre sayısı $96$.
*   **2. Katman (Max Pool):** Filtre boyutu $3 \times 3$, stride $2$, padding $0$.
**Soru:** 2. Katman (Max Pool) işleminden sonra elde edilecek olan özellik haritasının nihai hacmi (En $\times$ Boy $\times$ Derinlik) ne olur?

**Çözüm:**
*   **Adım 1 (Conv Katmanı Çıktısı):**
    $O_1 = \frac{227 - 11 + 0}{4} + 1 = \frac{216}{4} + 1 = 54 + 1 = 55$
    96 filtre olduğu için hacim: $55 \times 55 \times 96$
*   **Adım 2 (Max Pool Katmanı Çıktısı):**
    $O_2 = \frac{55 - 3 + 0}{2} + 1 = \frac{52}{2} + 1 = 26 + 1 = 27$
    Havuzlama katmanları derinliği (kanal sayısını) değiştirmez.
*   **Sonuç:** Nihai Hacim: $\mathbf{27 \times 27 \times 96}$

---

### **Soru 12: Parametre Kıyaslaması (CNN vs MLP)**
$32 \times 32 \times 3$ boyutlarındaki bir görüntüyü işlemek istiyorsunuz.
*   **CNN Yaklaşımı:** 10 adet $5 \times 5$ boyutunda filtre kullanıyorsunuz.
*   **MLP Yaklaşımı:** Görüntüyü düzleştirip 3072 boyutlu bir vektör yapıyor ve 100 nöronlu tek bir gizli katmana bağlıyorsunuz.
**Soru:** Her iki yaklaşımın ilk katmanındaki "Eğitilebilir Toplam Parametre" sayısını (bias dahil) hesaplayınız. Aradaki farkın temel sebebini açıklayınız.

**Çözüm:**
*   **CNN Parametreleri:** $(5 \times 5 \times 3 + 1 \text{ bias}) \times 10 \text{ filtre} = (75 + 1) \times 10 = \mathbf{760}$
*   **MLP Parametreleri:** $(32 \times 32 \times 3) \text{ girdi} = 3072$. $(3072 \times 100) + 100 \text{ bias} = \mathbf{307.300}$
*   **Sebep (Structural Prior):** MLP her piksel için ayrı ağırlık öğrenmeye çalışırken, CNN **Ağırlık Paylaşımı (Weight Sharing)** kullanarak küçük bir filtreyi tüm resimde gezdirilir. Bu, görüntülerdeki yerel komşuluk yapısını korur ve parametre verimliliği sağlar.

---

### **Soru 13: Dengesiz Veri Setlerinde Metrik Tuzağı**
10.000 kişilik bir veri setinde yalnızca 10 kişi hastadır. Modeliniz herkese istisnasız "Sağlıklı" demektedir.
**Soru:** Bu modelin Accuracy ve Recall değerlerini hesaplayınız. Sadece Accuracy'ye bakmanın neden tehlikeli olduğunu açıklayınız.

**Çözüm:**
*   **Değerler:** $TP = 0$, $TN = 9990$, $FP = 0$, $FN = 10$.
*   **Accuracy:** $(0 + 9990) / 10000 = \mathbf{\%99.9}$
*   **Recall:** $0 / (0 + 10) = \mathbf{\%0}$
*   **Yorum:** Sadece Accuracy'ye bakarsak %99.9 ile harika bir model sanırız, ancak model aslında hasta olan kimseyi bulamamıştır (Recall %0). Sınıf dengesizliği olan durumlarda Accuracy yanıltıcıdır.

---

### **Soru 14: LeNet-5 Teorik Analizi (Tam Bağlantı)**
**Soru:** LeNet-5'te C3 katmanındaki 16 filtrenin hepsi S2'deki 6 haritanın tamamına bağlansaydı (tam bağlantılı evrişim), parametre sayısı kaç olurdu? Bu tasarımın dezavantajı ne olurdu?

**Çözüm:**
*   **Hesaplama:** Bir filtrenin hacmi $5 \times 5 \times 6$ olurdu. 
    Parametre: $(5 \times 5 \times 6 + 1) \times 16 = 151 \times 16 = \mathbf{2416}$
*   **Dezavantaj:** Asimetrik bağlantı simetriyi kırarak farklı özelliklerin öğrenilmesini sağlar. Tam bağlantı durumunda filtreler birbirine benzer özellikler öğrenme riski taşır ve hesaplama yükü artar.

---

### **Soru 15: Çoklu-Görev (Multi-task) Kayıp Fonksiyonu Tasarımı**
Otonom bir araç için hem koordinat ($x, y$) tahmini hem de araç tipi sınıflandırması (Taksi, Ambulans, Sivil) yapan bir ağ tasarlıyorsunuz.
**Soru:** Çıktı katmanında kaç düğüm olmalı? Hangi aktivasyon ve loss fonksiyonları kullanılmalıdır?

**Çözüm:**
*   **Düğüm Sayısı:** Koordinatlar için 2, sınıflandırma için 3, toplam **5**.
*   **Koordinat Tahmini (Regresyon):** Aktivasyon: Linear. Loss: MSE veya MAE.
*   **Araç Sınıflandırması (Sınıflandırma):** Aktivasyon: Softmax. Loss: Categorical Cross Entropy.
*   **Eğitim:** İki ayrı loss'un ağırlıklı toplamı (Total Loss) minimize edilir.

---

### **Soru 16: Görüş Alanı (Receptive Field) Analizi**
Girdi boyutunuz $10 \times 10$'dur. Havuzlama olmadan ardışık 3 adet $3 \times 3$ (stride=1, padding=0) evrişim katmanı uygulanıyor.
**Soru:** 3. katman çıktısındaki tek bir piksel, orijinal girdide kaç piksellik bir alanı görmektedir?

**Çözüm:**
*   **1. Katman (L1):** 1 piksel girdide $3 \times 3$ alan görür. (Çıktı $8 \times 8$)
*   **2. Katman (L2):** 1 piksel girdide $5 \times 5$ alan görür. (Çıktı $6 \times 6$)
*   **3. Katman (L3):** 1 piksel girdide $7 \times 7$ alan görür. (Çıktı $4 \times 4$)
*   **Sonuç:** Receptive Field boyutu $\mathbf{7 \times 7}$'dir.

---

### **Soru 17: Bias-Variance ve Öğrenme Eğrileri**
Training Loss %40'ta, Validation Loss %43'te sabitlenmiş ve bir türlü düşmüyor.
**Soru:** Problem nedir? Çözüm için 3 adım yazınız.

**Çözüm:**
*   **Problem:** Yüksek Bias (**Underfitting**). Model veriyi öğrenmek için yeterince karmaşık değil.
*   **Çözümler:** 
    1. Modeli derinleştirmek (Katman/nöron sayısını artırmak).
    2. Regularization (Dropout vb.) kısıtlamalarını esnetmek.
    3. Daha fazla özellik (feature engineering) eklemek veya eğitim süresini artırmak.

---

### **Soru 18: Regresyon Performansı ($R^2$ Anlamı)**
Ev fiyatları varyansı $100.000^2$, modelin MSE değeri ise $25.000^2$'dir.
**Soru:** $R^2$ skorunu hesaplayınız. $R^2 = 0$ çıkması ne anlama gelir?

**Çözüm:**
*   **Hesaplama:** $R^2 = 1 - \frac{MSE}{Varyans} = 1 - \frac{25.000^2}{100.000^2} = 1 - 0.0625 = \mathbf{0.9375 \text{ (\%93.75)}}$
*   **Anlamı:** $R^2 = 0$ olması, modelin hiçbir bağıntı öğrenemediği ve sadece verilerin ortalamasını tahmin eden "boş" bir model gibi davrandığı anlamına gelir.

---

### **Soru 19: Downsampling (Max Pooling vs Strided Conv)**
Boyut küçültmek için Max Pooling mi yoksa Strided Conv mu tercih edilmeli? 
**Soru:** Bu iki yöntemin farkını açıklayınız.

**Çözüm:**
*   **Max Pooling:** Parametresiz ve deterministiktir. Sadece en büyük değeri seçer. Hesaplama yükü azdır ve konumsal bağımsızlık sağlar.
*   **Strided Conv:** Eğitilebilir ağırlıklara sahiptir. Ağ, boyut küçültürken pikselleri nasıl birleştireceğini kendi öğrenir. Daha esnektir ancak parametre sayısını artırır.

---

### **Soru 20: Eğitim Dinamikleri (Batch ve Learning Rate)**
2.000.000 fotoğraflık veri, Batch Size 500. 
**Soru:** 3 Epoch sonunda kaç güncelleme yapılır? Çok yüksek Learning Rate seçilirse ne gözlemlenir?

**Çözüm:**
*   **Güncelleme Hesabı:** $2.000.000 / 500 = 4000$ adım/epoch. 3 Epoch sonunda: $4000 \times 3 = \mathbf{12.000}$ güncelleme.
*   **Anomali:** Çok yüksek Learning Rate (örn: 0.5), gradyanların minimum noktayı ıskalamasına ve savrulmasına (divergence) neden olur. Loss grafiği zikzaklar çizer veya sonsuza doğru patlar.

---
---

# Bölüm 3: Doğru/Yanlış ve Teknik Senaryolar (Sınav Pratiği)

Bu bölüm, teorik bilginin teknik gerekçelerle desteklenmesi ve hatalı senaryoların teşhis edilmesi üzerine odaklanmaktadır.

---

## 1. Kısım: Doğru/Yanlış ve Teknik Gerekçeler

### **Soru 21: Havuzlama ve Model Karmaşıklığı**
"Derin öğrenme mimarilerinde (örneğin LeNet-5'te) kullanılan Maksimum Havuzlama (Max Pooling) katmanları, ağa ekstra ağırlık (weight) parametreleri ekleyerek modelin daha karmaşık özellikleri (features) öğrenmesini sağlar."

**Çözüm:**
*   **Karar:** **YANLIŞ**
*   **Neden:** Maksimum Havuzlama (Max Pooling) katmanlarının hiçbir eğitilebilir parametresi (ağırlık veya bias) yoktur. Deterministik bir şekilde, üzerine oturduğu penceredeki en büyük sayıyı seçip diğerlerini atar. Ağın öğrenme kapasitesini artırmaz; aksine parametre ihtiyacını ve işlem yükünü azaltarak boyut küçültme (downsampling) yapar.

---

### **Soru 22: Dengesiz Veri ve Performans Metrikleri**
"Bir bankanın kredi kartı dolandırıcılık (fraud) tespit sistemini geliştiriyorsunuz. Elinizdeki veri setinde $100.000$ yasal işleme karşılık, sadece $50$ adet dolandırıcılık işlemi var. Bu modelin başarısını değerlendirmek için ROC Eğrisi (ROC-AUC) yerine, Precision-Recall Eğrisi (PR-AUC) kullanmak daha doğrudur."

**Çözüm:**
*   **Karar:** **DOĞRU**
*   **Neden:** Dengesiz veri setlerinde True Negative (TN) sayısı çok büyük olduğu için ROC eğrisi aşırı iyimser sonuçlar verebilir. Precision ve Recall metrikleri TN değerini formüllerinde barındırmadıkları için, nadir sınıfın (fraud) tespit edilmesindeki gerçek başarıyı çok daha net gösterirler.

---

### **Soru 23: Padding ve Boyut İlişkisi**
"Bir evrişim (Convolution) işleminde Stride miktarını 1 tutup, aynı (Same) Padding yöntemini kullanırsanız, işlem sonucunda çıkan özellik haritasının boyutu orijinal girdi boyutundan daha büyük olur."

**Çözüm:**
*   **Karar:** **YANLIŞ**
*   **Neden:** "Same Padding" kullanılmasının asıl amacı boyutu büyütmek değil, orijinal boyutu korumaktır. Kenarlara eklenen dolgu pikselleri sayesinde filtrenin resmi küçültme etkisi nötrlenir. Girdi $32 \times 32$ ise çıktı da tam olarak $32 \times 32$ kalır.

---

## 2. Kısım: Senaryo Analizi ve Hata Teşhisi

### **Soru 24: Mimari Tasarım Hatası (Aktivasyon Fonksiyonu)**
Bir CNN modelinin son katmanı `Dense(10, activation='relu')` olarak kodlanmıştır (10 sınıflı nesne tanıma için). Buradaki hata nedir ve nasıl düzeltilmelidir?

**Çözüm:**
*   **Hata:** ReLU aktivasyonu çok sınıflı sınıflandırma için uygun değildir; çıktıları bir olasılık dağılımına dönüştürmez ve negatif olmayan herhangi bir değer üretebilir.
*   **Doğru Müdahale:** Çok sınıflı problemlerde çıktı düğümlerinin toplamının 1.0 olmasını sağlayan **Softmax** aktivasyon fonksiyonu kullanılmalıdır.
    *   *Düzeltilmiş Kod:* `model.add(Dense(10, activation='softmax'))`

---

### **Soru 25: Eğitim Dinamikleri Teşhis Hatası (Underfitting vs Overfitting)**
Bir öğrenci hem eğitim hem de test hatasının çok yüksek seviyelerde yatay kaldığını görerek "Modelim Overfitting oluyor, Dropout eklemeliyim" demiştir. Bu teşhis neden yanlıştır ve çözüm ne olmalıdır?

**Çözüm:**
*   **Neden Yanlış:** Eğer model Overfitting (ezberleme) olsaydı, Eğitim Hatasının çok düşük olması gerekirdi. Her iki hatanın da yüksek olması modelin hiç öğrenemediğini (Underfitting) gösterir. Dropout eklemek öğrenmeyi daha da zorlaştırarak durumu kötüleştirir.
*   **Doğru Müdahale:** Modelin kapasitesi artırılmalıdır (daha fazla katman/filtre eklemek) veya eğitim süresi (Epoch) artırılmalıdır. Bu durum "Yüksek Bias" problemidir.
