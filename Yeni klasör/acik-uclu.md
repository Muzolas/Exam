# Açık Uçlu Sorular

## Soru 1
GitHub üzerinde pull request süreci nasıl işler? Code review'un önemini açıklayın ve bir örnek verin.

**Örnek Cevap:** Pull request, dal değişikliğini ana dala birleştirme talebidir. Code review, inceleme, yorum ve onay aşamalarını içerir. Önemli çünkü hataları erken yakalar ve ekip standartlarını korur. Örnek: UserService'te e-posta doğrulama özelliği için review sırasında eksik test önerilebilir.

## Soru 2
Jenkins pipeline'ında bir Java Spring Boot projesi için temel aşamaları tanımlayın. Hangi araçları kullanırsınız?

**Örnek Cevap:** Aşamalar: Checkout (kod çekme), Build (Maven ile derleme), Test (JUnit çalıştırma), Package (JAR üretme), Deploy (Docker imajı oluşturma). Araçlar: Maven, JUnit, Docker.

## Soru 3
Docker kullanarak bir uygulamanın konteynerleştirilme sürecini adım adım açıklayın. Dockerfile örneği verin.

**Örnek Cevap:** Adımlar: Dockerfile yazma (base imaj, bağımlılıklar, komutlar), build (docker build), run (docker run). Örnek Dockerfile: FROM openjdk:17, COPY target/app.jar app.jar, CMD ["java", "-jar", "app.jar"].

## Soru 4
CI/CD hattında deployment sonrası rollback stratejisi nedir? Farklı ortamlar (staging, production) için nasıl uygulanır?

**Örnek Cevap:** Rollback, önceki sürüme geri dönmedir. Staging'de otomatik test sonrası, production'da manuel onay sonrası uygulanır. Docker ile önceki imajı yeniden çalıştırarak yapılır.

## Soru 5
Bu derslerdeki örnek proje (user-service) için tam bir CI/CD pipeline tasarlayın. Git'ten başlayarak deployment'a kadar aşamaları listeleyin.

**Örnek Cevap:** 1. Git commit/push, 2. Jenkins trigger, 3. Build (Maven), 4. Test, 5. Docker imaj oluştur, 6. Staging'e deploy, 7. Test sonrası onay, 8. Production'a deploy, 9. Monitoring ve rollback hazır.

## Soru 6
Git'te conflict çözümü nasıl yapılır? Bir örnek verin.

**Örnek Cevap:** Conflict işaretleri (<<<<<<<, =======, >>>>>>>) arasındaki kodları düzenle, stage et ve commit et. Örnek: UserService'te iki dalda değişiklik varsa, ortak kısmı koru.

## Soru 7
Jenkins'te bir pipeline'ı nasıl yapılandırırsınız? Örnek kod verin.

**Örnek Cevap:** Jenkinsfile ile Declarative pipeline tanımla. Örnek: pipeline { agent any; stages { stage('Build') { steps { sh 'mvn clean compile' } } } }

## Soru 8
Docker Compose'un faydaları nelerdir? Bir örnek docker-compose.yml verin.

**Örnek Cevap:** Çoklu konteyner yönetimi, ağ ve volume otomatik. Örnek: services: app: image: myapp; db: image: postgres.

## Soru 9
CI/CD'de monitoring ve logging neden önemlidir?

**Örnek Cevap:** Hataları erken tespit eder, performans izler ve güvenilirlik sağlar. Production'da log'lar sorunları teşhis eder.

## Soru 10
Deployment stratejilerinden blue-green deployment'ı açıklayın.

**Örnek Cevap:** İki ortam (blue ve green) kullanılır. Yeni sürüm green'e deploy edilir, test sonrası trafik green'e yönlendirilir, blue yedek kalır.</content>
<parameter name="filePath">c:\Users\Beishang\Desktop\YMG 2\acik-uclu.md