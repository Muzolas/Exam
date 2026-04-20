# DevOps ve Sunucu Temelleri: Genel Sınav Özeti

Bu doküman, DevOps süreçleri, Git, Jenkins, Docker ve CI/CD prensiplerini kapsayan kapsamlı bir özet sunar.

---

## 1. DevOps ve Sunucu Temelleri (Bölüm 1)

Eskiden kodun canlıya alınması (deployment) manuel yapılırdı (FTP ile dosya atma, SSH ile bağlanma).

### Manuel Sürecin Sorunları
*   **İnsan Hatası:** Adımlar unutulabilir veya yanlış uygulanabilir.
*   **Ortam Tutarsızlığı:** "Benim bilgisayarımda çalışıyordu" sorunu; geliştirme ve üretim ortamlarının farklı olması.

### Çözüm: CI/CD
Sürekli Entegrasyon (CI) ve Sürekli Teslimat/Dağıtım (CD) süreçleri ile kodun derlenmesi, test edilmesi ve sunucuya aktarılması otomatikleştirilir. Yeni model, insan merkezli değil **otomasyon merkezlidir**.

---

## 2. Git ve GitHub ile Sürüm Kontrolü (Bölüm 2)

Git yalnızca kodları yedekleyen bir klasör değil, projenin zaman içindeki "anlık görüntülerini (snapshot)" tutan nesne tabanlı bir sistemdir.

### Temel Kavramlar ve İş Akışı
*   `git init`: Proje kök dizininde gizli `.git` klasörünü (nesne veritabanı) oluşturur.
*   `.gitignore`: Derleme artıkları (`target/`), IDE ayarları (`.idea/`) ve hassas verilerin depoya girmesini engeller.
*   **Staging Area (Tampon Bölge):** İndeks (Index) olarak da bilinir. `git add` ile dosyalar buraya alınır.
    *   `git add -p`: Değişiklikleri parça parça (hunk) eklemeyi sağlar, böylece bir dosyadaki farklı amaçlı kodlar farklı commitlere bölünebilir.
*   **Commit:** Projenin o anki güvenilir fotoğrafıdır (`git commit -m "mesaj"`).
    *   **Atomik Commit:** Her commit tek bir mantıksal değişikliği temsil etmelidir.
    *   `git diff --staged`: Commit öncesi stage edilmiş değişikliklerin son kontrolünü sağlar.
*   **Branch (Dal):** Ana koda zarar vermeden deneysel veya özellik bazlı çalışma alanı açar (`git checkout -b feature/yeniozellik`).

### Merge ve Rebase Karşılaştırması

| Özellik               | Merge                                                                   | Rebase                          |
| **Çalışma Mantığı** | İki dalı yeni bir "Merge Commit" ile bağlar. Üç yönlü karşılaştırma yapar. | Bir dalın commitlerini alır, diğerinin "ucuna" ekler. |
| **Geçmiş (History)** | Tarihsel gerçekliği korur, dallanmalar görünür kalır.                  | Geçmişi yeniden yazar, tek ve düz bir çizgi oluşturur. |
| **Kullanım Yeri** | Paylaşılan (ortak) dallarda güvenlidir.                                       | Yerel çalışma alanını (paylaşılmamış geçmişi) temizlemek için idealdir. |
| **Interaktif Rebase** | -                                                         | `git rebase -i` ile commitleri birleştirebilir (squash) veya mesajları düzeltebilirsiniz. |

### Çatışma (Conflict) ve Çözümü
Çatışma aynı satırların farklı dallarda değiştirilmesi durumunda oluşur.
*   **Triple-Way Merge:** Git, iki dalın ortak atasını (Common Ancestor) bulur ve değişiklikleri bu noktaya göre kıyaslar.
*   **Çözüm Süreci:** İlgili dosyada `<<<<<<< HEAD` ve `>>>>>>>` işaretleri arasındaki farklar manuel olarak düzenlenir, ardından `git add` ve `git commit` ile işlem bitirilir.

### Code Review ve GitHub
*   **Pull Request (PR):** Kodun ana dala alınmadan önce tartışıldığı, otomatik testlerden geçtiği ve ekip tarafından incelendiği yerdir.
*   **Anti-Pattern'ler:** Doğrudan `main` dalına push yapmak, devasa (yüzlerce satırlık) PR'lar açmak ve `fix`, `update` gibi anlamsız mesajlar kullanmak.


---

## 3. Jenkins ile Sürekli Entegrasyon (CI) (Bölüm 3)

CI'ın amacı kodun derlenmesi değil, **"ekip içi entegrasyon riskini denetim altına almaktır"**.

### Jenkins Mimarisi (Dağıtık Yapı)
*   **Controller (Master):** Sistemin yönetici merkezidir. Yapılandırmaları saklar, işleri planlar ve agent'larla iletişim kurar. **Anti-Pattern:** Controller üzerinde ağır build çalıştırmak sistemin kilitlenmesine yol açabilir.
*   **Agent (Worker):** İşlerin (build/test) fiilen çalıştığı makinelerdir. Farklı işletim sistemleri ve araç setleri (Java 17, Node.js vb.) agent düzeyinde ayrılır.
*   **Executor:** Bir agent üzerinde aynı anda çalışabilecek build yuvasıdır.
*   **Queue (Kuyruk):** Uygun executor bulunana kadar build taleplerinin bekletildiği alandır.
*   **Workspace:** İşin agent üzerinde koştuğu fiziksel klasördür. `deleteDir()` komutu ile her build öncesi temizlenmesi izolasyon için şarttır.

### Build Durumları
*   **SUCCESS:** Her şey yolunda.
*   **FAILURE:** Derleme hatası veya kritik sistem hatası.
*   **UNSTABLE:** Derleme başarılı ancak bazı testler (JUnit vb.) başarısız. Bu ayrım kalite kontrolü için kritiktir.

### Profesyonel Jenkinsfile (Declarative Pipeline)
"Pipeline as Code" yaklaşımı ile build mantığı projenin kendisiyle birlikte sürümlenir.

```groovy
pipeline {
    agent { label 'maven-jdk17' } 
    
    options {
        timestamps() // Loglarda zaman damgası gösterir
        buildDiscarder(logRotator(numToKeepStr: '10')) // Sadece son 10 build logunu tutar
        disableConcurrentBuilds() // Aynı anda iki build çalışmasını engeller
    }

    triggers {
        githubPush() // GitHub Webhook tetikleyici
    }

    stages {
        stage('Clean & Checkout') {
            steps {
                deleteDir() // Temiz workspace
                checkout scm
            }
        }
        stage('Build') {
            steps {
                sh 'mvn -B clean package -DskipTests'
            }
        }
        stage('Test') {
            steps {
                sh 'mvn -B test'
            }
            post {
                always {
                    junit 'target/surefire-reports/*.xml' // Test raporlarını Jenkins'e işler
                }
            }
        }
    }
}
```

### Güvenlik ve Kimlik Bilgileri
Şifreler ve API token'lar asla Jenkinsfile içine yazılmaz. **Credentials Store** üzerinde saklanır ve pipeline'a `withCredentials` veya `credentials()` fonksiyonu ile güvenle enjekte edilir.


---

## 4. Docker ile Konteynerizasyon (Bölüm 4)

Uygulamayı ve çalışması için gereken her şeyi (JDK, bağımlılıklar, OS kütüphaneleri) taşınabilir bir pakete çevirerek "ortam tutarsızlığı" sorununu çözer.

### VM vs. Konteyner
*   **VM (Sanal Makine):** Her uygulama için tam bir işletim sistemi (Guest OS) kurar. Yüksek kaynak tüketimi ve yavaş açılış süresi.
*   **Konteyner:** Host makinenin işletim sistemi çekirdeğini (Kernel) paylaşır. Çok daha hafiftir ve saniyeler içinde açılır.

### İzolasyon Mekanizmaları
*   **Namespaces:** Süreçlerin birbirini görmesini engeller (PID, Network, Mount izolasyonu).
*   **Cgroups (Control Groups):** Konteynırın CPU ve RAM gibi kaynak kullanımını sınırlandırır.

### Docker İç Mimarisi
İstek akışı şu şekildedir: **Docker CLI** (Komutlar) -> **Docker Daemon** (`dockerd` - yönetim) -> **containerd** (yaşam döngüsü) -> **runc** (düşük seviyeli çalıştırıcı).

### İmaj Katmanları ve Önbellekleme (Caching)
Docker imajları katmanlı bir yapıdadır. Her komut (`RUN`, `COPY`, `ADD`) yeni bir katman oluşturur. 
*   **Build Cache:** Docker, değişmeyen katmanları tekrar oluşturmaz. Dockerfile'da nadir değişen dosyaları (`pom.xml`) önce, sık değişenleri (`src/`) sonra kopyalamak build süresini (hızını) büyük ölçüde artırır.

### Multi-Stage Dockerfile
Güvenlik ve boyut için en kritik Docker pratiğidir. Derleme araçlarını (Maven) ve kaynak kodu son imajda bırakmaz, sadece çalışan JAR dosyasını alır.

```dockerfile
# 1. Aşama: Build (Ağır imaj, Maven + JDK içerir)
FROM maven:3.9.8-eclipse-temurin-17 AS build
WORKDIR /app
COPY pom.xml .
RUN mvn dependency:go-offline # Bağımlılıkları önbellekle
COPY src ./src
RUN mvn clean package -DskipTests

# 2. Aşama: Runtime (Hafif imaj, sadece JRE içerir)
FROM eclipse-temurin:17-jre-alpine
WORKDIR /app
# Güvenlik: Uygulamayı Root olmayan bir kullanıcıyla çalıştır
RUN addgroup -S spring && adduser -S spring -G spring
USER spring:spring

COPY --from=build /app/target/*.jar app.jar
ENTRYPOINT ["java", "-jar", "app.jar"]
```

### Kalıcı Veri: Volumes vs Bind Mounts
*   **Volume:** Docker tarafından yönetilen özel alan. Veritabanı verileri için önerilir.
*   **Bind Mount:** Bilgisayarınızdaki bir klasörü doğrudan konteynıra bağlar. Geliştirme anında kod senkronizasyonu için iyidir.


---

## 5. CI/CD, Deployment ve Uygulama (Bölüm 5 & 6)

Kodun derlenmiş hali (Artifact) tek başına bir değer ifade etmez; bunun hedef sunucuda çalışır hale gelmesi (Deploy) gerekir.

### Temel Kavram Ayrımı
*   **Build:** Kaynak koddan çalıştırılabilir çıktı (JAR, Image) üretme.
*   **Release:** Belirli bir sürümün dağıtıma aday olarak paketlenmesi.
*   **Deploy:** Paketin belirli bir ortamda (Staging, Prod) aktif hale getirilmesi.

### Teslimat ve Dağıtım Modelleri
*   **Continuous Delivery (Sürekli Teslimat):** Build ve test süreçleri otomatiktir. Canlıya (Production) geçiş için **"İnsan Onayı"** (Manual Approval) bekler. Güvenli ve kontrollü bir modeldir.
*   **Continuous Deployment (Sürekli Dağıtım):** Testlerden başarıyla geçen her commit, hiçbir insan müdahalesi olmadan **otomatik olarak** canlıya çıkar. Yüksek olgunluk gerektirir.

### Ortam (Environment) Hiyerarşisi
1.  **Development:** Ekip içi entegrasyonun ilk denendiği kararsız ortam.
2.  **Test:** Kalite kontrol ve otomatik testlerin yapıldığı yer.
3.  **Staging:** Canlı ortamın (Production) birebir kopyasıdır. Canlıya çıkmadan önceki son duraktır.
4.  **Production:** Gerçek kullanıcıların olduğu, hatanın maliyetli olduğu canlı ortam.

### Sürümleme ve Konfigürasyon Disiplini
*   **Etiketleme:** `latest` etiketi belirsizlik yaratır. Bunun yerine `<BUILD_NUM>-<GIT_SHA>` (Örn: `102-a1b2c3d`) kullanılmalıdır. Bu sayede hangi imajın hangi koda karşılık geldiği izlenebilir.
*   **Konfigürasyon:** İmaj her ortamda (Test, Prod) **aynıdır**. Değişen tek şey **Ortam Değişkenleri** (Environment Variables) olmalıdır (DB URL, Şifreler vb.).

### Deployment (Yayın) Stratejileri
*   **Recreate:** Eski sürümü kapat, yeniyi aç. (Kısa süreli kesinti olur - Downtime).
*   **Rolling Update:** Sunuculardaki örnekler tek tek (sırayla) yenisiyle değiştirilir. Kesinti olmaz.
*   **Blue-Green:** İki birebir aynı ortam vardır (Mavi: Eski, Yeşil: Yeni). Trafik bir router aracılığıyla bir anda Mavi'den Yeşil'e kaydırılır. Hata anında tersine çevirmek çok hızlıdır (Rollback).
*   **Canary:** Yeni sürüm önce kullanıcıların %5'ine açılır. Sorun yoksa kademeli olarak herkese yayılır. Risk yönetimi için en iyi modeldir.


---

## 6. Webhook ve CI Tetikleme (Bölüm 7)

Geliştirici kodu GitHub'a attığında Jenkins bunu nasıl anlar? Webhooklar "Olay Tabanlı" (Event-Driven) sistemlerin temelidir.

### Polling vs Webhook Karşılaştırması

| Özellik | Polling (Yoklama) | Webhook (Tetikleme) |
| :--- | :--- | :--- |
| **Mantık** | Jenkins belirli aralıklarla "Kod değişti mi?" diye sorar. | GitHub kod gelince Jenkins'e "Kod geldi!" diye bağırır. |
| **Gecikme** | Sorgu aralığı kadar gecikebilir (Örn: 5 dk). | Gerçek zamanlı (Milisaniyeler içinde). |
| **Kaynak** | Hiç değişiklik yokken bile trafik yaratır. | Sadece olay gerçekleştiğinde kaynak tüketir. |

### Webhook Çalışma Mekanizması ve Payload
GitHub, Jenkins'in `/github-webhook/` ucuna bir **HTTP POST** isteği atar. Bu isteğin gövdesinde (Body) **Payload (JSON)** verisi bulunur.
*   **Kritik Alanlar:** `ref` (Hangi dal?), `after` (Yeni Commit SHA), `head_commit` (Mesaj ve yazar bilgisi).

### Güvenlik (Webhook Secret)
Webhook bağlantısını güvence altına almak için GitHub'da bir **Secret** tanımlanır.
*   **HMAC Doğrulama:** GitHub, payload verisini bu secret ile imzalayarak `X-Hub-Signature-256` başlığına (Header) ekler.
*   **Doğrulama:** Jenkins, gelen imza ile kendi imzasını karşılaştırır; uyuşmuyorsa tetiklemeyi reddeder. Bu, "Man-in-the-Middle" saldırılarını engeller.

### Dayanıklılık ve Hız Sınırı (Throttle)
Aynı anda çok fazla push gelmesi Jenkins'i yorabilir.
*   **Throttle:** Jenkinsfile içinde belirli bir süre içinde (Örn: 5 dk) maksimum kaç build başlatılabileceği sınırlanabilir.

### Lokal Test ve Hata Ayıklama (Ngrok)
Lokaldeki bir Jenkins (`localhost:8080`) dışarıdan (GitHub'dan) gelen istekleri alamaz.
*   **Tünel Oluşturma:** `ngrok http 8080` komutu ile geçici bir genel URL elde edilir.
*   **Derinlemesine İnceleme:** Ngrok, `http://127.0.0.1:4040` adresinde bir web arayüzü sunar. Buradan gelen webhook paketlerinin başlıklarını (Header) ve JSON içeriğini (Body) tek tek inceleyebilir, Jenkins'in verdiği yanıtları (200 OK, 403 Forbidden vb.) kontrol edebilirsiniz.

