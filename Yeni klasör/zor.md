# DevOps ve Yazılım Yaşam Döngüsü - Sınav V2 (Zor Seviye) - Çözümlü

Bu sınav Bölüm 2-7 arası konuları kapsamaktadır. (Teknik Analiz ve Çözümler)

**Soru 1:** Docker mimarisindeki `containerd` ve `runc` bileşenlerinin rollerini ve bu iki bileşenin işletim sistemi çekirdeğiyle olan ilişkisini açıklayın.

**Cevap:** 
- **containerd:** Docker'ın yüksek seviyeli konteyner runtime'ıdır. Konteyner yaşam döngüsünü (imaj çekme, depolama yönetimi, ağ ayarları) yöneten bir daemon sürecidir.
- **runc:** OCI (Open Container Initiative) standartlarına göre konteynerleri fiilen başlatan ve çalıştıran düşük seviyeli (low-level) bir araçtır. 
- **İlişki:** `containerd`, işletim sistemi çekirdeğinden (kernel) namespace ve cgroups gibi izolasyon özelliklerini talep etmek için `runc`ı bir "executor" olarak kullanır. `runc` konteyneri başlattıktan sonra kapanır, `containerd` ise yönetime devam eder.

**Soru 2:** Jenkins "Multibranch Pipeline" yapısı nedir? Farklı dallarda (feature, develop, main) farklı `Jenkinsfile` kurguları kullanmanın dağıtım hattı güvenliği açısından avantajlarını analiz edin.

**Cevap:** 
Multibranch Pipeline, bir veri havuzundaki (repository) her bir branch için otomatik olarak ayrı bir Pipeline projesi oluşturur.
- **Güvenlik Avantajı:** Her branch'in kendi `Jenkinsfile` kurgusuna sahip olması, "branch isolation" sağlar. Örneğin; `main` branch'i sadece prod ortamına erişebilen kimlik bilgilerini (credentials) kullanırken, bir `feature` branch'inin bu bilgilere erişimi engellenebilir. Bu durum, yetkisiz kişilerin bir özellik dalı üzerinden sisteme kritik kod sızdırmasını zorlaştırır.

**Soru 3:** Dockerfile'da `ENTRYPOINT` talimatının "exec form" (`["java", "-jar", "..."]`) ile "shell form" (`java -jar ...`) arasındaki `SIGTERM` sinyali işleme farkını ve PID 1 ilişkisini açıklayın.

**Cevap:** 
- **Exec Form:** Uygulama, konteyner içinde **PID 1** olarak çalıştırılır. Bu sayede işletim sisteminden gelen `SIGTERM` gibi durdurma sinyallerini doğrudan alır ve "Graceful Shutdown" (zarif kapatma) yapabilir.
- **Shell Form:** Komut `/bin/sh -c` altında bir alt süreç olarak çalıştırılır. Bu durumda PID 1 olan süreç kabuktur (shell). Kabuk, kendisine gelen sinyalleri uygulama sürecine iletmediği için konteyner kapatılırken uygulama aniden sonlandırılır (SIGKILL), veri kaybı yaşanabilir.

**Soru 4:** "Blue-Green Deployment" stratejisinde Load Balancer (Yük Dengeleyici) katmanının kritik rolünü ve iki ortam arası geçişte veri tutarlılığı (database consistency) açısından dikkat edilmesi gerekenleri açıklayın.

**Cevap:** 
Blue-Green, iki özdeş ortamın (Blue: Canlı, Green: Yeni) yan yana çalışmasıdır.
- **Load Balancer Rolü:** Trafiği tek bir hamleyle (switch) %100 oranında eski versiyondan yenisine aktarmak için kullanılır. 
- **Veri Tutarlılığı:** Geçiş anında veri kaybını önlemek için her iki ortamın da **aynı veritabanına** bağlanması veya veritabanı şema değişikliklerinin "backward compatible" (geriye dönük uyumlu) olması şarttır. Eğer ayrı DB'ler kullanılıyorsa, geçiş anında "Read-Only Mode" veya çift yönlü senkronizasyon (Dual-sync) gerekebilir.

**Soru 5:** GitHub Webhook güvenliği için kullanılan "Secret Token" ile payload imzalama (signing) sürecinin sunucu tarafında (Jenkins) nasıl doğrulanması gerektiğini açıklayın.

**Cevap:** 
GitHub, gönderdiği her isteğin (payload) gövdesini ve belirlenen "Secret" anahtarını kullanarak bir **HMAC-SHA256** hash imzası oluşturur ve bunu `X-Hub-Signature-256` başlığıyla gönderir. Sunucu tarafı (Jenkins), elindeki aynı gizli anahtar ve gelen ham veri (raw body) ile kendi hash'ini hesaplar. Eğer sunucunun hesapladığı hash ile gelen başlıktaki imza eşleşirse, isteğin gerçekten GitHub'dan geldiği ve yolda değiştirilmediği doğrulanmış olur.

**Soru 6:** Docker'da `bridge` network ile `overlay` network arasındaki farkı; hangi kullanım senaryolarında hangisinin zorunlu olduğunu belirtin.

**Cevap:** 
- **Bridge Network:** Tek bir Docker host'u üzerindeki konteynerlerin birbirleriyle haberleşmesini sağlar. Lokal testler ve tek sunuculu yapılar için standarttır.
- **Overlay Network:** Birden fazla fiziksel host üzerinde (Docker Swarm veya Kubernetes ortamında) çalışan konteynerlerin, aralarında sanal bir tünel (VXLAN) kurarak sanki aynı ağdaymış gibi haberleşmesini sağlar. **Multi-node (çok düğümlü)** bir cluster mimarisi kurgulanıyorsa Overlay network kullanımı zorunludur.

**Soru 7:** Jenkins Pipeline içinde `input` adımı (step) kullanılarak oluşturulan bir manuel onay mekanizmasının, "Continuous Delivery" modelindeki yerini örnekleyin.

**Cevap:** 
Manuel onay (`input` step), otomasyon zincirinin üretim (Production) öncesi son kapısıdır. Continuous Delivery modelinde kod her an canlıya çıkmaya hazırdır ancak son tetikleme için bir insanın (QA veya Product Manager) onayı beklenir. Örnek: "Staging testleri bitti, canlıya geçilsin mi?" sorusuna verilecek onay, risk yönetimini ve kontrollü dağıtımı sağlar.

**Soru 8:** Bir Maven projesinin derleme aşamasında `mvn dependency:go-offline` komutunun kullanılmasının, CI (Jenkins) performansı ve build izolasyonu üzerindeki etkisini değerlendirin.

**Cevap:** 
Bu komut, projenin ihtiyaç duyduğu tüm kütüphaneleri (dependencies) önceden indirip yerel depoya kaydeder.
- **Performans:** Derleme (build) sırasında internete çıkma zorunluluğunu ortadan kaldırdığı için ağ bazlı gecikmeleri engeller ve CI sürecini hızlandırır.
- **İzolasyon:** Build sunucusunun internet erişimi olmadığı ("Air-gapped") güvenli ortamlarda bile derleme işleminin hatasız ve tekrarlanabilir (reproducible) şekilde yapılmasını garanti eder.

**Soru 9:** Docker'da "Rootless Mode" nedir? Konteynere sızılması durumunda, rootless yapıdaki bir sürecin ana makineye (host) verebileceği zararın neden daha sınırlı olduğunu açıklayın.

**Cevap:** 
Rootless Mode, Docker daemon ve konteynerlerin sistemde root yetkisi olmayan normal bir kullanıcı üzerinden çalıştırılmasıdır.
- **Güvenlik:** Kullanıcı namespace (User Namespace) teknolojisi sayesinde; bir saldırgan konteyner içinde root olsa bile, bu konteyner dışındaki (host makinedeki) sıradan ve yetkisiz bir kullanıcıya eşlenir. Bu sayede saldırgan, konteynerden kaçsa bile ana makinede kritik dosyalara erişemez veya sistem ayarlarını değiştiremez.

**Soru 10:** Git geçmişine (commit history) yanlışlıkla basılan (push edilen) hassas bir veriyi (örn: API şifresi) sadece son commiti silerek mi, yoksa tüm geçmişi temizleyerek mi düzeltmelisiniz? İzlenmesi gereken yöntem nedir?

**Cevap:** 
Sadece son commiti silmek yeterli değildir; çünkü Git, veriyi tüm eski snapshot'larda saklamaya devam eder. 
- **Yöntem:** Veri, tüm git geçmişinden (commit history) tamamen kazınmalıdır. Bunun için `git filter-repo` veya `BFG Repo-Cleaner` gibi araçlar kullanılmalıdır. Geçmiş temizlendikten sonra `git push --force` ile uzak depo güncellenmelidir. Ayrıca, sızan anahtar/şifre her ihtimale karşı "compromised" kabul edilerek derhal iptal edilmeli ve yenilenmelidir.
