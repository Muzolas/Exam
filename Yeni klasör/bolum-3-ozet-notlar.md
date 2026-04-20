# Bölüm 3: Jenkins ve Sürekli Entegrasyon (CI)

Bu bölüm, yazılımın ekip ortamında otomatik olarak doğrulanması, Jenkins mimarisi ve Pipeline-as-Code (Jenkinsfile) prensiplerini kapsar.

---

## 1. CI Neden Gereklidir?

### 1.1 Manuel Build Problemleri
*   ** JDK/Bağımlılık Farklılıkları:** Geliştiricilerin yerel makinelerindeki farklılıklar build hatalarına yol açar.
*   **Gecikmiş Entegrasyon:** Hataların geç fark edilmesi, entegrasyon maliyetini artırır.
*   **Standart Yoksunluğu:** Ekip içinde derleme ve test süreçlerinin kişiye bağlı olması.

### 1.2 Sürekli Entegrasyon (CI) İlkeleri
*   **Küçük ve Sık Commitler:** Riskleri dağıtır.
*   **Otomatik Doğrulama:** Derleme ve testlerin insan eli değmeden çalışması.
*   **Hızlı Geri Bildirim:** Hatanın dakikalar içinde raporlanması.

---

## 2. Jenkins Mimarisi

Jenkins, **Controller-Agent** (Master-Slave) mimarisiyle çalışır.

```mermaid
graph TD
    A[Jenkins Controller] -->|Planlama & Yönetim| B(Agent Linux - Maven/JDK)
    A -->|Planlama & Yönetim| C(Agent Windows - .NET)
    A -->|Planlama & Yönetim| D(Agent Cloud - Docker)
    B --> E[Executor 1]
    B --> F[Executor 2]
```

*   **Controller:** Yapılandırmayı saklar, işleri planlar. Build yükünü üzerinde taşıması **istenmez**.
*   **Agent (Worker):** İşleri fiilen çalıştıran makinedir.
*   **Executor:** Bir agent üzerinde aynı anda kaç build'in çalışabileceğini belirleyen yuva.
*   **Workspace:** Projenin agent üzerindeki fiziksel çalışma dizini.

---

## 3. Jenkins Pipeline ve Jenkinsfile

Build mantığının kodla tanımlanmasıdır (**Pipeline-as-Code**).

### 3.1 Declarative Pipeline Yapısı
En yaygın ve standart yaklaşımdır.

```groovy
pipeline {
    agent any // Build nerede çalışacak?
    
    stages {
        stage('Checkout') {
            steps {
                checkout scm // GitHub'dan kodu çek
            }
        }
        stage('Build') {
            steps {
                sh 'mvn -B clean package -DskipTests'
            }
        }
        stage('Test') {
            steps {
                sh 'mvn test'
            }
            post {
                always {
                    junit 'target/surefire-reports/*.xml' // Test raporlarını topla
                }
            }
        }
    }
}
```

### 3.2 Build Durumları
*   **SUCCESS:** Her şey yolunda.
*   **FAILURE:** Derleme hatası veya kod hatası.
*   **UNSTABLE:** Kod derlendi ama bazı testler başarısız oldu.
*   **ABORTED:** Kullanıcı build'i durdurdu.

---

## 4. CI Süreci Adımları (Life Cycle)

1.  **Commit:** Geliştirici kodu gönderir.
2.  **Webhook:** GitHub, Jenkins'e "değişiklik oldu" bildirimi yapar.
3.  **Agent Seçimi:** Jenkins uygun bir agent ayırır.
4.  **Checkout:** Kod çekilir.
5.  **Build:** Maven/Gradle ile derleme.
6.  **Test:** Birim testleri çalıştırılır.
7.  **Sonuç:** Raporlar üretilir, ekip bilgilendirilir.

---

## 5. Kaçınılması Gereken Hatlar (Anti-Patterns)

*   **Controller'da Build Çalıştırmak:** Sunucunun kararlılığını bozar.
*   **Kirli Workspace:** Eski build dosyalarını temizlemeden (deleteDir) başlamak.
*   **Testleri Atlamak:** `mvn install -DskipTests` sadece "ayaktayız" yanılgısı yaratır.
*   **Credential Gömmek:** Şifreleri Jenkins Credentials Store yerine Jenkinsfile içine yazmak.

---

> [!TIP]
> **UNSTABLE** durumu Jenkins'in en güçlü yanlarından biridir; derleme hatası (teknik) ile test hatası (mantıksal) arasındaki farkı görmeni sağlar.
