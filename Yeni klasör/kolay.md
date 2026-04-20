# DevOps ve Yazılım Yaşam Döngüsü - Sınav V2 (Kolay Seviye) - Çözümlü

Bu sınav Bölüm 2-7 arası konuları kapsamaktadır.

**Soru 1:** Git'te `git fetch` ve `git pull` komutları arasındaki temel fark nedir?
**Cevap:** `git fetch`, uzak depodaki (remote) değişiklikleri yerel veritabanına indirir ancak mevcut çalışmanızı (branch) güncellemez. `git pull` ise önce `fetch` yapar, ardından bu değişiklikleri mevcut dalınızla otomatik olarak birleştirir (merge).

**Soru 2:** Jenkins'te bir build (derleme) sonucunun "UNSTABLE" (Kararsız) olması ne anlama gelir?
**Cevap:** Build/derleme işlemi teknik olarak başarıyla tamamlanmış ve kod paketlenmiştir; ancak birim testlerinin (unit tests) başarısız olması veya kod kalitesi standartlarının karşılanamaması durumunda build "UNSTABLE" olarak işaretlenir.

**Soru 3:** Docker'da "Host" ağ modu (network mode) kullanıldığında konteynerin ağ izolasyonu nasıl etkilenir?
**Cevap:** Ağ izolasyonu tamamen ortadan kalkar. Konteyner, kendine ait bir IP adresi almak yerine doğrudan ana (host) makinenin ağ arayüzünü ve portlarını kullanır.

**Soru 4:** Yerelde build ettiğiniz bir Docker imajını Docker Hub'a yüklemek (push etmek) için hangi adımları izlemelisiniz?
**Cevap:** 
1. `docker login` ile giriş yapılır.
2. `docker tag <imaj_id> <kullanici_adi>/<repo_adi>:<etiket>` ile uygun formatta etiketlenir.
3. `docker push <kullanici_adi>/<repo_adi>:<etiket>` komutuyla gönderilir.

**Soru 5:** Jenkins Pipeline (Jenkinsfile) içerisinde `environment` bloğu hangi amaçla kullanılır?
**Cevap:** Pipeline'ın geneline veya belirli aşamalarına (stage) özgü değişkenler (API key, DB URL, ortam adı vb.) tanımlamak için kullanılır. Bu değişkenlere tüm adımlardan (steps) erişilebilir.

**Soru 6:** Git'te yerel bir daldaki (branch) isimlendirme hatasını düzeltmek için hangi komutu kullanırsınız?
**Cevap:** `git branch -m <yeni_isim>` komutu kullanılır.

**Soru 7:** Docker'da `docker logs -f <container_id>` komutundaki `-f` (follow) parametresi ne işe yarar?
**Cevap:** Log çıktısını canlı (real-time) olarak izlemeyi sağlar. Konteyner yeni log ürettikçe ekran otomatik olarak güncellenir.

**Soru 8:** CI/CD süreçlerinde üretilen "Artifact" (Artefakt) kavramına bir örnek verin (Örn: Java projesi için).
**Cevap:** Derleme süreci sonunda ortaya çıkan ve dağıtıma hazır olan `.jar` veya `.war` dosyaları birer artefakttır.

**Soru 9:** GitHub'da bir projeyi "Fork" etmek ile kendi makinenize "Clone" etmek arasındaki farkı kısaca açıklayın.
**Cevap:** **Fork**, projenin GitHub sunucuları üzerinde bir kopyasını oluşturur. **Clone** ise projenin bir kopyasını kendi yerel bilgisayarınıza indirir.

**Soru 10:** Dockerfile içerisinde yazılan `EXPOSE 8080` komutu, portu tek başına dış dünyaya erişilebilir kılar mı?
**Cevap:** Hayır. `EXPOSE` sadece belgesel amaçlıdır. Portu dış dünyaya açmak için konteyner çalıştırılırken `-p 8080:8080` (port mapping) parametresi kullanılmalıdır.
