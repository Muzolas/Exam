# Bölüm 4: Docker ve Konteynerleşme

Docker, uygulamanın tüm bağımlılıklarıyla birlikte izole bir ortamda paketlenmesini sağlayarak "benim makinemde çalışıyor" sorununu çözer.

---

## 1. Konteyner vs. Sanal Makine (VM)

| Özellik | Sanal Makine (VM) | Konteyner (Docker) |
| :--- | :--- | :--- |
| **Çekirdek (Kernel)** | Her VM'in kendi çekirdeği vardır. | Ana makinenin çekirdeğini paylaşır. |
| **Hız** | Dakikalar içinde açılır. | Saniyeler içinde açılır. |
| **Boyut** | GB'lar seviyesindedir. | MB'lar seviyesindedir. |
| **İzolasyon** | Tam (Donanım seviyesinde). | Süreç (Process) seviyesinde. |

```mermaid
graph LR
    subgraph "Sanal Makine"
    A[Donanım] --> B[Hipervizör]
    B --> C1[OS + Uygulama]
    B --> C2[OS + Uygulama]
    end
    subgraph "Docker"
    D[Donanım] --> E[İşletim Sistemi]
    E --> F[Docker Engine]
    F --> G1[Konteyner 1]
    F --> G2[Konteyner 2]
    end
```

---

## 2. Docker Temel Bileşenleri

1.  **Image (İmaj):** Uygulamanın ve ortamın dondurulmuş şablonu (Salt okunur).
2.  **Container (Konteyner):** İmajın çalışan canlı örneği (Yazılabilir katman taşır).
3.  **Dockerfile:** İmajın nasıl üretileceğini tanımlayan reçete.
4.  **Registry:** İmajların saklandığı depo (örn: Docker Hub).

---

## 3. İmaj Katmanları (Layered Filesystem)

Docker imajları üst üste bindirilmiş katmanlardan oluşur.
*   Bir katman değiştiğinde sadece o ve üzerindekiler yeniden build edilir.
*   **Avantaj:** Depolama tasarrufu ve hızlı build süreci.

```dockerfile
# Multi-stage Dockerfile Örneği (Tavsiye Edilen)
# 1. Aşama: Build (Ağır araçlar burada kalır)
FROM maven:3.9.8-eclipse-temurin-17 AS build
WORKDIR /workspace
COPY pom.xml .
RUN mvn dependency:go-offline
COPY src src
RUN mvn package -DskipTests

# 2. Aşama: Çalıştırma (Sadece gerekli olanlar taşınır)
FROM eclipse-temurin:17-jre
WORKDIR /app
# Sadece JAR dosyasını kopyalayarak güvenliği ve hızı artırıyoruz
COPY --from=build /workspace/target/*.jar app.jar
EXPOSE 8080
USER nobody 
ENTRYPOINT ["java", "-jar", "app.jar"]
```

---

## 4. Ağ ve Veri Yönetimi

### 4.1 Networking
*   **Bridge (Varsayılan):** Konteynerler arası iç haberleşme.
*   **Host:** İzolasyonu kaldırır, doğrudan ana makine portlarını kullanır.
*   **Overlay:** Birden fazla fiziksel makinedeki konteynerleri bağlar.

### 4.2 Veri Kalıcılığı (Volumes)
Konteynerler silindiğinde içindeki veriler de silinir. Verileri korumak için:
*   **Volume:** Docker tarafından yönetilen özel alan.
*   **Bind Mount:** Ana makinedeki bir klasörü konteyner içine bağlamak.

---

## 5. Docker Compose

Birden fazla servisli (DB + API + UI) yapıları tek bir dosyada yönetmek için kullanılır.

```yaml
version: '3.8'
services:
  api:
    build: .
    ports: ["8080:8080"]
    depends_on: [db]
  db:
    image: postgres:15
    volumes: ["db-data:/var/lib/postgresql/data"]

volumes:
  db-data:
```

---

> [!IMPORTANT]
> **.dockerignore** kullanmak build context'i küçültür ve gereksiz dosyaların (örn: `.git`, `node_modules`) daemon'a gönderilmesini engelleyerek build süresini kısaltır.
