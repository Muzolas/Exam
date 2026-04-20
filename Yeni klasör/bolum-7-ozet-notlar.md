# Bölüm 7: Webhook Mekanizması ve Otomatik Tetikleme

Webhook, bir olay (push, pull request vb.) gerçekleştiğinde dış sistemlerin (Jenkins gibi) anlık olarak bilgilendirilmesini sağlar.

---

## 1. Neden Webhook?

| Yöntem | Çalışma Şekli | Gecikme | Kaynak Tüketimi |
| :--- | :--- | :--- | :--- |
| **Polling (Yoklama)** | Jenkins 5 dk'da bir "Değişiklik var mı?" diye sorar. | Yüksek (5 dk'ya kadar) | Yüksek (Gereksiz trafik) |
| **Webhook** | GitHub, değişiklik olduğu anda "Hey, build al!" der. | Yok (Anlık) | Düşük (Sadece olay anında) |

```mermaid
sequenceDiagram
    participant Dev as Geliştirici
    participant GH as GitHub
    participant NG as Ngrok (Tünel)
    participant JK as Jenkins

    Dev->>GH: git push origin main
    Note over GH: "Push" Olayı Algılandı
    GH->>NG: HTTP POST (Payload) gönderir
    NG->>JK: İsteği Lokal Jenkins'e İletir
    JK->>JK: Build Başlatılır
    JK-->>Dev: Build Sonucu (Success/Fail)
```

---

## 2. Webhook Payload Nedir?

GitHub, POST isteğinin içinde **JSON** formatında detaylı bilgi (Payload) gönderir:
*   `ref`: Hangi branch'e push yapıldı? (`refs/heads/main`)
*   `head_commit.id`: En son commit SHA.
*   `pusher.email`: Kim push yaptı?
*   `repository.name`: Hangi projede değişiklik oldu?

---

## 3. Lokal Testin Zorluğu ve Ngrok Çözümü

### 3.1 İnternet Erişim Problemi
GitHub buluttadır, Jenkins ise genellikle yerel ağda (localhost) çalışır. GitHub, `http://localhost:8080` adresine ulaşamaz.

### 3.2 Ngrok Tünel Mantığı
Ngrok, senin yerel makinendeki bir portu internete açık güvenli bir URL ile eşleştirir.
*   **Komut:** `ngrok http 8080`
*   **Sonuç:** `https://a1b2-c3d4.ngrok.io` -> `localhost:8080`

Artık GitHub'a payload URL olarak bu ngrok adresini verebilirsin.

---

## 4. Webhook Güvenliği

Webhook URL'ni bilen herkes Jenkins'i gereksiz yere meşgul edebilir. Güvenlik için:
1.  **Secret Token (HMAC):** GitHub'a bir şifre (secret) verirsin. GitHub isteği bu şifreyle imzalar. Jenkins gelen imzayı doğrular.
2.  **IP Kısıtlaması:** Sadece GitHub'ın IP adreslerinden gelen isteklere izin verilir.
3.  **Throttle:** Çok sık gelen istekleri sınırlandırarak (Rate Limit) sistemi korur.

---

## 5. Jenkinsfile Tetikleyici Örneği

Jenkins'in webhook'lara yanıt vermesi için pipeline içinde trigger tanımlanmalıdır:

```groovy
pipeline {
    agent any
    triggers {
        githubPush() // GitHub Webhook'u dinle
    }
    stages {
        stage('Build') {
            steps {
                echo "Webhook tetiklendi, build basliyor..."
            }
        }
    }
}
```

---

> [!TIP]
> **Ngrok Web Arayüzü:** `http://localhost:4040` adresinden ngrok'a gelen istekleri görebilir, GitHub'ın gönderdiği payload'ın içeriğini canlı olarak inceleyebilirsin.
