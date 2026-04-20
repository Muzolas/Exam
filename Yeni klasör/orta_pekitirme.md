# DevOps ve Yazılım Yaşam Döngüsü - Pekiştirme Sınavı (Orta Seviye) - Çözümlü

**Soru 1:** Jenkins Pipeline'da `post { success { ... } }` ve `post { always { ... } }` blokları arasındaki fark nedir? Bir build başarısız (Failure) olduğunda bu bloklardan hangisi çalışmaya devam eder?
**Cevap:** `success` sadece build başarıyla tamamlandığında çalışır. `always` ise build sonucu ne olursa olsun (Success, Failure, Unstable) **her zaman** çalışır. Build başarısız olduğunda sadece `always` bloğu çalışır.

**Soru 2:** Docker Compose'da `depends_on` kullandınız ancak veritabanı tam olarak hazır olmadan uygulama bağlanmaya çalıştığı için hata alıyorsunuz. Sadece `depends_on`'ın konteynerin "başlamasını" (up) beklemesi bu senaryoda neden yetersiz kalır?
**Cevap:** Çünkü `depends_on` sadece işletim sistemi seviyesinde konteyner sürecinin başlamasını kontrol eder. Veritabanı uygulamasının içten içe tamamen başlatılıp bağlantıları kabul etmeye hazır (ready) hale gelmesi daha uzun sürebilir. Bu durumda konteyner "hizmet veremez" haldeyken uygulama bağlanmaya çalışır ve hata alır.

**Soru 3:** Bir Git dalını birleştirirken (merge) neden bazen yeni bir "Merge Commit" oluşur da bazen sadece dalın göstergesi ileri kayar (Fast-forward)? Geçmişin doğrusal (lineer) kalması için hangisi tercih edilir?
**Cevap:** Eğer hedef dalda feature dalı ayrıldıktan sonra yeni bir commit atılmamışsa **Fast-forward** olur. Eğer kollar ayrılmış (diverged) ise **Merge Commit** (3 yönlü birleştirme) gerekir. Geçmişin doğrusal ve temiz kalması için **Fast-forward** (genellikle `rebase` ile birlikte) tercih edilir.

**Soru 4:** Üretim (Production) ortamında imaj etiketi olarak `latest` kullanmak neden "mutability" (değişkenlik) riski taşır? "Digest" (SHA256) kullanmanın sağladığı teknik garanti nedir?
**Cevap:** `latest` bir etikettir ve her zaman en yeni imajı işaret edecek şekilde değiştirilebilir (mutable). Bu, sisteminizin habersiz güncellenmesine ve hataya açık olmasına neden olur. **Digest (Immutable)** ise imaj içeriğinin benzersiz parmak izidir; Digest kullanıldığında imajın kod seviyesinde tek bir bitinin bile değişmediği garanti edilir.

**Soru 5:** Jenkins Pipeline'da `agent { label 'maven-jdk17' }` tanımı neyi amaçlar? Bu tanımın "Distributed Build" (Dağıtık Yapı) ile olan ilişkisini açıklayın.
**Cevap:** Bu tanım, ilgili build işinin sadece Maven ve JDK 17 yüklü olan özel bir Jenkins Agent (Slave) üzerinde çalıştırılmasını sağlar. Dağıtık yapıda işlerin kapasiteye ve yeteneklere göre farklı makinelere dağıtılmasını sağlayarak Controller üzerindeki yükü hafifletir.

**Soru 6:** Git'te `git reset --hard HEAD~1` komutu tam olarak ne yapar? Bu komut sonrasında çalışma dizinindeki kaydedilmemiş değişikliklerin durumu ne olur?
**Cevap:** Mevcut dalı bir önceki commit'e geri döndürür. `--hard` parametresi nedeniyle çalışma dizinindeki (working directory) ve staging area'daki **tüm kaydedilmemiş değişiklikler kalıcı olarak silinir.**

**Soru 7:** Docker'da "Katman Önbelleği" (Layer Cache) nedir? Dockerfile içinde `COPY . .` satırını en başa koymak bu önbelleği nasıl olumsuz etkiler?
**Cevap:** Docker, her `RUN`, `COPY`, `ADD` adımının sonucunu bir katman olarak önbellekler. `COPY . .` satırı projedeki her dosyayı kapsadığı için, koddaki en ufak bir karakter değişikliği bile bu katmanı ve sonraki tüm katmanları (örn: ağır bağımlılık yüklemeleri) geçersiz kılar, bu da build süresini çok uzatır.

**Soru 8:** GitHub Webhook "Push" olayı geldiğinde Jenkins'in sadece belirli bir branch (örn: `main`) için pipeline'ı yürütmesini istiyorsanız, bunu Jenkinsfile içinde hangi yapı ile kurgularsınız?
**Cevap:** Jenkinsfile içinde stage seviyesinde `when { branch 'main' }` koşulu kullanılarak sadece ana dalda dağıtım yapılması sağlanabilir.

**Soru 9:** Docker Compose'da adlandırılmış bir volume (örn: `- db_data:/var/lib/mysql`) tanımlamak neden kritik bir zorunluluktur? Konteyner her kapatılıp açıldığında veri bütünlüğü nasıl korunur?
**Cevap:** Konteyner silinse veya güncellense bile verilerin Docker tarafından yönetilen kalıcı bir alanda (`db_data`) saklanmasını sağlar. Adlandırılmış volume'ler, anonim volume'lere göre daha yönetilebilirdir ve kazara silinme riskine karşı daha güvenlidir.

**Soru 10:** `docker exec -it` komutundaki `-t` (tty) parametresi teknik olarak neyi sağlar? Bu parametre olmadan sadece `-i` (interactive) kullanırsanız terminal ekranında neyi göremezsiniz/yapamazsınız?
**Cevap:** `-t` bir pseudo-TTY (yalancı terminal) tahsis eder. Bu olmazsa terminaldeki komut satırı bekleyişini (örn: `root@id:/#`), renkli çıktıları ve ok tuşlarıyla geçmişte gezinme gibi interaktif özellikleri kullanamazsınız; sadece düz bir metin girişi/çıkışı yapabilirsiniz.