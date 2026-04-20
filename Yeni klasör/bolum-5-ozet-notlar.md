# Bölüm 5: Sürekli Teslimat, Dağıtım ve Deployment Teorisi

CI (Sürekli Entegrasyon) kodun doğruluğunu sınar; CD (Delivery/Deployment) ise bu kodun bir sunucuda çalışır hale gelmesini (deployment) sağlar.

---

## 1. Temel İş Akışı: Build -> Release -> Deploy

1.  **Build:** Kaynak koddan çalıştırılabilir çıktı (JAR veya Docker imajı) üretilir.
2.  **Release:** Belirli bir sürümün "yayına hazır" olarak paketlenmesi ve etiketlenmesidir.
3.  **Deploy:** Paketin hedef ortamda (Staging/Prod) fiilen çalıştırılmasıdır.

---

## 2. CDelivery vs. CDeployment

| Kavram | Fark | Onay Mekanizması |
| :--- | :--- | :--- |
| **Continuous Delivery** | Uygulama her an yayına hazırdır. | **Manuel Onay** (İnsan düğmeye basar). |
| **Continuous Deployment** | Otomatik testlerden geçen kod direkt canlıya çıkar. | **Tam Otomatik** (İnsan müdahalesi yoktur). |

```mermaid
graph LR
    A[Kod] --> B[CI: Test/Build]
    B --> C{CD Metodu?}
    C -->|Delivery| D[Manuel Onay]
    D --> E[Production]
    C -->|Deployment| E
```

---

## 3. Ortam Yönetimi (Environments)

Uygulamanın geçtiği duraklar:
1.  **Local:** Geliştiricinin kendi bilgisayarı.
2.  **Dev/Test:** Ekip içi ilk paylaşılan alan.
3.  **Staging:** Canlı sistemin (Production) birebir kopyası olan hazırlık alanı.
4.  **Production:** Gerçek kullanıcıların olduğu canlı alan.

---

## 4. Yayın Stratejileri

Yenis sürümü canlıya alırken riskleri nasıl yönetiriz?

### 4.1 Rolling Update
*   **Mantık:** Sunuculardaki eski versiyonlar teker teker yenisiyle değiştirilir.
*   **Avantaj:** Kesinti olmaz.

### 4.2 Blue-Green Deployment
*   **Mantık:** İki özdeş ortam vardır. Yeni versiyon "Green"e kurulur, trafik LB (Load Balancer) üzerinden aniden oraya yönlendirilir.
*   **Avantaj:** Anında geri dönüş (rollback) imkanı.

### 4.3 Canary Deployment
*   **Mantık:** Yeni sürüm önce trafiğin küçük bir kısmına (%5) açılır. Sorun yoksa yaygınlaştırılır.
*   **Avantaj:** En güvenli yöntemdir.

---

## 5. Deployment Prensipleri

*   **Immutable Infrastructure:** Bir sunucuyu güncellemek yerine, yenisini kurup eskisini kapatmak.
*   **Artifact Isolation:** Bir kez üretilen imaj (artifact) tüm ortamlarda (Test/Staging/Prod) değiştirilmeden kullanılmalıdır. Sadece ayarlar (Environment Variables) değişir.
*   **Rollback Planı:** Dağıtımın her aşamasında geri dönüş adımı net olmalıdır.

---

> [!WARNING]
> **latest etiketi tehlikelidir!** Üretim ortamlarında imajlara `v1.2.3` veya `SHA-ID` gibi belirgin etiketler verilmelidir; aksi halde hangi sürümün çalıştığı izlenemez hale gelir.
