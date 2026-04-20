# DevOps ve Yazılım Yaşam Döngüsü - Pekiştirme Sınavı (Kolay Seviye) - Çözümlü

**Soru 1:** Docker'da "Host" network modu ile "Bridge" network modu arasındaki en temel izolasyon farkı nedir?
**Cevap:** **Bridge** modu, konteyneri izole bir sanal ağa koyar ve host makine ile arasında bir ağ katmanı (network namespace) oluşturur. **Host** modu ise bu izolasyonu tamamen kaldırır; konteyner doğrudan ana makinenin IP adresini ve portlarını kullanır.

**Soru 2:** `docker run -p 8080:80` komutundaki 8080 ve 80 portları sırasıyla hangi tarafları (Host makine / Konteyner) temsil eder?
**Cevap:** **8080** host makinedeki (fiziksel bilgisayar) portu, **80** ise konteynerin içindeki (uygulamanın dinlediği) portu temsil eder.

**Soru 3:** Bir konteynerin loglarını anlık olarak (yeni loglar geldikçe ekrana düşecek şekilde) izlemek için hangi parametre kullanılmalıdır?
**Cevap:** `-f` veya `--follow` parametresi kullanılır. (Örn: `docker logs -f <id>`)

**Soru 4:** Yereldeki `my-app:1.0` imajını Docker Hub'a göndermeden önce neden `docker tag` yaparak kullanıcı adınızla (örn: `beishang/my-app:1.0`) yeniden etiketlemeniz gerekir?
**Cevap:** Docker Hub'ın, push edilen imajı hangi kullanıcı hesabına ve hangi depoya (repository) kaydedeceğini anlaması için imajın `kullanici_adi/imaj_adi:etiket` formatında olması zorunludur.

**Soru 5:** Docker'da `docker images` çıktısındaki "SIZE" (Boyut) değeri neyi ifade eder? Katmanlı yapı ile bir ilgisi var mıdır?
**Cevap:** "SIZE", imajı oluşturan tüm salt okunur (read-only) **katmanların toplam boyutunu** ifade eder. Katmanlı yapı sayesinde aynı taban imajı kullanan farklı imajlar diskte ortak alan kullanır ancak `images` çıktısında her biri toplam boyutunu gösterir.

**Soru 6:** Bir konteyneri durdurduğunuzda (`docker stop`), o konteynerin içindeki veriler (Volume kullanılmıyorsa) hemen silinir mi? Yoksa konteyner silinene (`docker rm`) kadar durmuş vaziyette içeride durmaya devam mı eder?
**Cevap:** Konteyner içindeki veriler **hemen silinmez.** Konteyner "Exited" durumuna geçer ve siz `docker rm` ile konteyneri tamamen silene kadar veriler içinde (writable layer) korunmaya devam eder.

**Soru 7:** Docker Hub'a imaj göndermek (push) için terminalde ilk yapılması gereken hazırlık/giriş komutu nedir?
**Cevap:** `docker login` komutu ile kimlik doğrulaması yapılmalıdır.

**Soru 8:** Konteynerlerin birbirini isimleriyle (DNS gibi) bulabilmesi, hangi ağ modunda otomatik olarak çalışır? (Varsayılan bridge mi, yoksa kullanıcı tanımlı bridge mi?)
**Cevap:** Sadece **kullanıcı tanımlı bridge** (user-defined bridge) ağlarında otomatik DNS çözümleme çalışır. Varsayılan (default) bridge ağında konteynerler birbirini sadece IP ile bulabilir.

**Soru 9:** Jenkins Pipeline'da `post { failure { ... } }` bloğu tam olarak hangi durumda tetiklenir?
**Cevap:** Pipeline içindeki herhangi bir adımda hata oluştuğunda (derleme hatası, test başarısızlığı veya script hatası) ve build durumu **FAILURE** değerine döndüğünde tetiklenir.

**Soru 10:** `git log` komutu ile `git status` arasındaki temel fark nedir? Hangisi geçmişe, hangisi şu anki duruma odaklanır?
**Cevap:** `git status` o andaki çalışma dizini ve staging area durumuna (değişen/eklenen dosyalar) odaklanır. `git log` ise projenin **commit geçmişine** (kim, ne zaman, hangi mesajla commit attı) odaklanır.
