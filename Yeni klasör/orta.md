# DevOps ve Yazılım Yaşam Döngüsü - Sınav V2 (Orta Seviye) - Çözümlü

Bu sınav Bölüm 2-7 arası konuları kapsamaktadır.

**Soru 1:** Git'teki "Merge Commit" (Üç yönlü birleştirme) yaklaşımı ile "Fast-forward" merge arasındaki temel farkı açıklayın.
**Cevap:** **Fast-forward**, hedef dalda yeni commit yoksa sadece göstergenin ileri taşınmasıdır. **Merge Commit** ise daldan ayrıldıktan sonra her iki kolda da yeni commitler varsa, bu kolları birleştiren yeni bir "birleştirme düğümü" (merge node) oluşturur.

**Soru 2:** Jenkins Pipeline'da `post` bloğu içinde yer alan `always` ve `unstable` durumlarının çalışma mantığını karşılaştırın.
**Cevap:** `always` bloğu, build sonucu ne olursa olsun (Success, Failure, Unstable) çalışır. `unstable` bloğu ise sadece build sonucunun "Kararsız" (testlerin geçmemesi durumu) olarak belirlendiği durumlarda çalışır.

**Soru 3:** Docker projesinde `.dockerignore` dosyası kullanılmadığında, "build context" boyutu ve güvenliği nasıl olumsuz etkilenebilir?
**Cevap:** Gereksiz dosyalar (örn: `node_modules`, dev çıktıları) Docker Daemon'a gönderildiği için build süreci çok yavaşlar. Güvenlik açığı olarak ise `.env`, gizli anahtarlar veya SSH dosyaları kazara imajın içine dahil edilebilir.

**Soru 4:** "Staging" ortamının konfigürasyon ve altyapı olarak "Production" ortamına olabildiğince benzemesi (mirroring) neden hayatidir?
**Cevap:** "Farklı ortamlarda farklı davranış" sorununu (it works on my machine but not on prod) engellemek içindir. Altyapı farklarından kaynaklanabilecek hataların canlıya geçmeden önce yakalanmasını sağlar.

**Soru 5:** Docker Compose'da `depends_on` talimatı, bir servisin sadece konteynerinin başlamasını mı sağlar, yoksa o servisin (örn: veritabanı) tamamen "hazır" olmasını mı bekler?
**Cevap:** Sadece konteynerin işletim sistemi seviyesinde **başlatılmasını** (started) sağlar. Uygulamanın içeride tamamen ayağa kalkıp bağlantı kabul etmesini (ready) beklemez.

**Soru 6:** GitHub Webhook tarafından gönderilen JSON payload'ı içindeki `modified` (değişen dosyalar) listesi, Jenkins'e hangi kararları vermesinde yardımcı olabilir?
**Cevap:** Jenkins, sadece belirli dosyalar veya dizinler (örn: `src/`) değiştiğinde build başlatmaya, eğer sadece dökümanlar (`docs/`) değiştiyse build'i atlamaya karar verebilir.

**Soru 7:** Jenkins'te "Build Discarder" (logRotator) ayarının sistem kaynakları (disk alanı) açısından önemini açıklayın.
**Cevap:** Eski build kayıtlarını, artefaktları ve logları belirli bir sayıdan veya süreden sonra silerek sunucunun disk alanının tükenmesini engeller.

**Soru 8:** Docker'da bir imajın "Digest" (SHA256) değeri ile "Tag" (etiket) değeri arasındaki fark nedir? Neden üretim (production) ortamlarında Digest kullanımı daha güvenlidir?
**Cevap:** **Tag** (etiket) değiştirilebilir (mutable) bir göstergedir; `latest` etiketi yarın farklı bir koda işaret edebilir. **Digest** ise içeriğin kriptografik özetidir ve asla değişmez (immutable). Digest kullanımı, üretim ortamında imajın içeriğinin tam olarak beklendiği gibi kalmasını garanti eder.

**Soru 10:** Bir Docker konteynerine shell ile bağlanmak için kullandığımız `docker exec -it <id> sh` komutundaki `-it` parametreleri neyi temsil eder?
**Cevap:** `-i` (Interactive), konteynerin standart girişini (STDIN) açık tutar; `-t` (TTY) ise bir terminal ekranı/arayüzü tahsis eder. İkisi birlikte interaktif bir terminal deneyimi sunar.

**Soru 9:** Git'te `git reset --soft` ve `git reset --hard` komutlarının çalışma dizini üzerindeki etkilerini karşılaştırın.
**Cevap:** `--soft` sadece HEAD'i geri çeker, değişiklikleri staging area'da korur. `--hard` ise hem HEAD'i geri çeker hem de çalışma dizini ve staging area'daki tüm kaydedilmemiş değişiklikleri kalıcı olarak siler.
