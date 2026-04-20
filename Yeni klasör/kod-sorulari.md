# Kod Soruları: DevOps Derslerinden 20 Tane

Bu sorular, ders içeriklerinden türetilmiş kod örnekleri ve pratik uygulamalar üzerine odaklanır. Her soru, kod parçasıyla ilgili bilgi gerektirir. Cevaplar için örnekler verilmiştir.

## 1. Git Komutu
Aşağıdaki komut ne yapar?  
`git checkout -b feature/new-login`  
**Cevap:** Yeni bir dal oluşturur ve ona geçer (feature/new-login).

## 2. Git Komutu
Bu komut dizisi ne sağlar?  
`git add src/main/java/UserService.java`  
`git commit -m "Add email validation"`  
**Cevap:** Sadece UserService.java dosyasını staging'e ekler ve commit alır.

## 3. Git Conflict
Aşağıdaki conflict işaretlerini nasıl çözersiniz? (Kısa açıklama)  
```  
<<<<<<< HEAD  
if (email == null) throw new Exception();  
=======  
if (email.isBlank()) throw new Exception();  
>>>>>>> feature/validation  
```  
**Cevap:** İki koşulu birleştir: `if (email == null || email.isBlank()) throw new Exception();` sonra git add ve commit.

## 4. Jenkins Pipeline
Aşağıdaki Declarative pipeline aşaması ne yapar?  
```  
stage('Build') {  
  steps {  
    sh 'mvn clean compile'  
  }  
}  
```  
**Cevap:** Maven ile projeyi temizler ve derler.

## 5. Jenkins Pipeline
Bu Scripted pipeline parçası ne döndürür?  
```  
def result = sh(script: 'mvn test', returnStatus: true)  
if (result != 0) {  
  error('Tests failed')  
}  
```  
**Cevap:** Testleri çalıştırır, başarısız olursa hata verir.

## 6. Docker Komutu
`docker run -d -p 8080:8080 myapp` ne yapar?  
**Cevap:** myapp imajından konteyner başlatır, detach modda, port 8080'i map eder.

## 7. Dockerfile
Aşağıdaki Dockerfile ne üretir?  
```  
FROM openjdk:17  
COPY target/app.jar app.jar  
CMD ["java", "-jar", "app.jar"]  
```  
**Cevap:** Java 17 tabanlı imaj, JAR dosyasını kopyalar ve çalıştırır.

## 8. Docker Compose
Bu docker-compose.yml ne tanımlar?  
```  
services:  
  db:  
    image: postgres  
  app:  
    image: myapp  
    depends_on:  
      - db  
```  
**Cevap:** Postgres veritabanı ve ona bağımlı uygulama servisi.

## 9. Git Rebase
`git rebase main` komutu ne yapar? Örnek senaryo verin.  
**Cevap:** Mevcut dalın commit'lerini main dalının üzerine taşır. Örnek: Feature dalındaki commit'ler main'in sonuna eklenir.

## 10. Jenkins Job
Jenkins'te bir job'u webhook ile tetiklemek için ne yapılır? Kısa açıklama.  
**Cevap:** GitHub repository ayarlarından webhook eklenir, Jenkins URL'sine POST gönderir.

## 11. Git Log
`git log --oneline` çıktısı ne gösterir?  
**Cevap:** Commit'leri tek satırda, kısa SHA ve mesajla listeler.

## 12. Docker Volume
`docker run -v /host/data:/container/data myapp` ne sağlar?  
**Cevap:** Host'taki /host/data dizinini konteyner /container/data'ya bağlar, veri kalıcılığı için.

## 13. Jenkins Pipeline
Bu aşama ne için kullanılır?  
```  
stage('Test') {  
  steps {  
    sh 'mvn test'  
  }  
  post {  
    always {  
      junit 'target/surefire-reports/*.xml'  
    }  
  }  
}  
```  
**Cevap:** Testleri çalıştırır ve sonuçları Jenkins'e raporlar.

## 14. Git Merge
`git merge feature/branch` sonrası merge commit oluşur mu? Neden?  
**Cevap:** Evet, iki dalın geçmişini birleştirir ve yeni commit üretir.

## 15. Docker Build
`docker build -t myapp:v1 .` ne yapar?  
**Cevap:** Geçerli dizindeki Dockerfile'dan myapp:v1 etiketli imaj oluşturur.

## 16. Jenkins Agent
Jenkins agent'ında neden farklı OS'ler kullanılır? Örnek verin.  
**Cevap:** Farklı platform gereksinimleri için. Örnek: Linux agent Maven, Windows agent .NET.

## 17. Git Push
`git push origin feature/login` ne gönderir?  
**Cevap:** Yerel feature/login dalını origin uzak deposuna gönderir.

## 18. Docker Logs
`docker logs <container_id>` ne gösterir?  
**Cevap:** Konteynerin stdout/stderr çıktısını gösterir.

## 19. Jenkins Pipeline
Bu kod ne yapar?  
```  
pipeline {  
  agent any  
  stages {  
    stage('Deploy') {  
      steps {  
        sh 'docker-compose up -d'  
      }  
    }  
  }  
}  
```  
**Cevap:** Herhangi bir agent'ta docker-compose ile servisleri başlatır.

## 20. Git Status
`git status` çıktısında "modified" ne anlama gelir?  
**Cevap:** Dosya değiştirilmiş ama staging'e alınmamış.</content>
<parameter name="filePath">c:\Users\Beishang\Desktop\YMG 2\kod-sorulari.md