# Bölüm 6: Uygulamalı CI/CD ve Monorepo Deployment

Bu bölüm, `CICDOrnek` projesi üzerinden Backend (Spring Boot), Frontend (React) ve Database (Postgres) bileşenlerinin birlikte nasıl deploy edildiğini gösterir.

---

## 1. Uygulama Mimarisi (Monorepo)

Uygulama üç ana parçadan oluşur ve her biri Dockerize edilmiştir:
*   **Backend:** Spring Boot API (Port 4343).
*   **Frontend:** React + Nginx (Port 4242).
*   **Postgres:** Veritabanı (Port 5544).

### Sistem Akışı ve Etkileşim
```mermaid
sequenceDiagram
    participant User as Kullanıcı Tarayıcı
    participant FE as Frontend (Nginx/React)
    participant BE as Backend (Spring Boot)
    participant DB as Postgres (DB)

    User->>FE: Sayfayı Aç (Port 4242)
    FE->>BE: API İsteği gönder (/api/auth/login)
    BE->>DB: Kullanıcı sorgula
    DB-->>BE: Kullanıcı bilgisi
    BE-->>FE: JWT Token / Yanıt
    FE-->>User: Arayüz Güncellenir
```

---

## 2. CI/CD Pipeline: Uçtan Uca Akış

Jenkins üzerinden yürütülen bu süreçte, hem frontend hem de backend imajları aynı anda üretilir.

```mermaid
graph TD
    A[Git Push] --> B[Jenkins Tetikleme]
    B --> C[Paralel Build]
    subgraph "Paralel İşlem"
    C --> D1[Backend: Maven Test & Docker Build]
    C --> D2[Frontend: Docker Build]
    end
    D1 --> E[Docker Push: Registry]
    D2 --> E
    E --> F[Staging: SSH ile Deploy]
    F --> G[Onay Bekleme: Production Approval]
    G --> H[Production: SSH ile Deploy]
```

---

## 3. Kritik Yapılandırma Dosyaları

### 3.1 Üretim Odaklı Docker Compose (`docker-compose.deploy.yml`)
Uzak sunucuda `build` yapmak yerine, önceden hazırlanmış imajları çekeriz.

```yaml
services:
  backend:
    image: ${BACKEND_IMAGE} # Jenkins'ten gelen versiyonlu etiket
    environment:
      SPRING_DATASOURCE_URL: jdbc:postgresql://postgres:5432/yemek_siparis
    ports: ["4343:4343"]
  frontend:
    image: ${FRONTEND_IMAGE}
    ports: ["4242:4242"]
  postgres:
    image: postgres:16-alpine
```

### 3.2 Jenkinsfile Snippet (Paralel İşlem & İleri Doğrulama)
```groovy
stage('Build Images') {
    parallel {
         stage('Backend') { 
             steps { sh 'docker build -t $BACKEND_IMAGE ./backend' } 
         }
         stage('Frontend') { 
             steps { sh 'docker build -t $FRONTEND_IMAGE ./frontend' } 
         }
    }
}
stage('Staging Validation') {
    steps {
        sh 'ssh $STAGING_HOST "curl -fsS http://localhost:4343/api/menu"' 
    }
}
```

---

## 4. Deployment Sonrası Kontrol Listesi

Bir deployment'ın başarılı olduğunu anlamak için:
1.  **Health Check:** `curl` ile API uç noktalarına (`/api/auth/login` vb.) istek atılır.
2.  **Log Takibi:** `docker logs --tail 50 yemek-backend` komutuyla çalışma anı hataları (Runtime) izlenir.
3.  **İmaj Doğrulama:** `docker ps` ile doğru etiketli imajların çalıştığı teyit edilir.

---

## 5. Rollback Stratejisi

Eğer hata alınırsa, Jenkins üzerinden "Bir önceki başarılı Build" parametresiyle SSH komutu tekrar çalıştırılır ve imaj etiketleri eski sürüme çekilir.

> [!IMPORTANT]
> **Orkestrasyonun Gücü:** Backend ve Frontend aynı anda güncellenmezse uyumsuzluk (Incompatibility) oluşabilir. Bu yüzden her iki servis aynı pipeline içinde, aynı versiyon etiketiyle dağıtılmalıdır.
