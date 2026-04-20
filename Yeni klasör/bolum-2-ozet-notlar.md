# Bölüm 2: Git ve GitHub Özet Çalışma Notları

Bu notlar, DevOps mühendisliği perspektifiyle Git ve GitHub kullanımını, ekip içi iş birliği süreçlerini ve otomasyon entegrasyonunu kapsar.

---

## 1. Temel Mimari ve Kavramlar

### 1.1 Snapshot (Anlık Görüntü) vs. Diff (Fark)
*   **Git'in Farkı:** Git, dosyaların sadece değişen satırlarını değil, projenin o andaki **bütünsel anlık görüntüsünü (snapshot)** kaydeder.
*   **DevOps Avantajı:** Herhangi bir anda sistemin tam olarak ne durumda olduğu (commit SHA) kesin olarak bilinir ve güvenilir geri dönüş (rollback) imkanı sağlar.

### 1.2 Git Çalışma Alanları
1.  **Working Directory:** Bilgisayarındaki normal klasör (henüz izlenmeyen veya değişen dosyalar).
2.  **Staging Area (Index):** "Hazırlık alanı". Hangi değişikliklerin commite gireceğinin seçildiği tampon bölge.
3.  **Local Repo:** `.git` klasörü (geçmişin kaydedildiği yer).
4.  **Remote Repo:** GitHub gibi paylaşılan alan (ekip iş birliği).

---

## 2. Proje Başlangıcı ve Yaşam Döngüsü

### 2.1 İlk Kurulum
*   `git init`: Depoyu başlatır (gizli `.git` klasörü oluşur).
*   `.gitignore`: Gereksiz dosyaların (derleme çıktıları, IDE ayarları) izlenmesini engeller.
    ```gitignore
    target/         # Java derleme klasörü
    *.iml           # IntelliJ ayarları
    .env            # Gizli şifreler (ASLA paylaşılan depoda olmamalı) 
    ```

### 2.2 Temel Akış
*   `git status`: Durumu gözlemle.
*   `git add <dosya>`: Değişikliği staging alanına al.
*   `git commit -m "Anlamlı mesaj"`: Değişikliği kalıcı geçmişe kaydet.

---

## 3. Paralel Geliştirme (Branching)

DevOps'ta **kısa ömürlü özellik dalları (short-lived feature branches)** kullanımı esastır. `main` dalı daima çalışır (production-ready) durumda olmalıdır.

```mermaid
gitGraph
   commit id: "Initial commit"
   branch feature/find-user-by-email
   checkout feature/find-user-by-email
   commit id: "Add findByEmail method"
   checkout main
   branch feature/email-validation
   checkout feature/email-validation
   commit id: "Add email regex check"
```

### Örnek Öncül Kod (Java)
```java
// UserService.java - Geliştiricilerin üzerinde çalıştığı temel sınıf
public void register(String id, String fullName, String email) {
    if (email == null || email.isBlank()) {
        throw new IllegalArgumentException("Email bos olamaz");
    }
    User user = new User(id, fullName, email);
    repository.save(user);
}
```

---

## 4. Ekip İş Birliği: Pull Request (PR) Süreci

PR süreci sadece kod birleştirme değil, bir **kalite kapısıdır**.

```mermaid
flowchart LR
    A[Feature Branch] --> B[Push to GitHub]
    B --> C[Open Pull Request]
    C --> D[CI: Otomatik Testler]
    D --> E[Human: Code Review]
    E -->|Revizyon Gerekli| A
    E -->|Onaylandı| F[Merge to Main]
```

### Kaliteli Bir Code Review İçin:
*   Değişiklik neden yapıldı? (Gerekçe)
*   Alternatif çözümler neden seçilmedi?
*   Testler yapıldı mı? (Birinci ağızdan kanıt)

---

## 5. Entegrasyon Stratejileri: Merge vs Rebase

### 5.1 Merge (Birleştirme)
*   **Mantık:** İki geçmişi yeni bir "Merge Commit" ile bağlar.
*   **Avantaj:** Tarihsel gerçekliği (dalların ne zaman ayrıldığını) korur.
*   **Dezavantaj:** Grafik çok karmaşıklaşabilir.

### 5.2 Rebase (Temelini Değiştirme)
*   **Mantık:** Kendi commitlerini hedef dalın (örn: main) sonuna taşır. Geçmişi yeniden yazar.
*   **Avantaj:** Doğrusal, tertemiz bir geçmiş sunar.
*   **Dezavantaj:** Paylaşılan dallarda kullanılırsa başkalarının geçmişini bozar.

> [!CAUTION]
> **Altın Kural:** Paylaşılan (Public/Main) dallarda asla rebase yapma! Sadece kendi yerel dalını güncel tutmak için rebase kullan.

---

## 6. Anti-Patternler (Kaçınılması Gerekenler)

| Anti-Pattern | Çözüm |
| :--- | :--- |
| Doğrudan `main` dalına push yapmak | Branch aç ve PR ile ilerle. |
| Dev gibi, 1000 satırlık PR'lar açmak | Küçük, atomik ve tek bir amaca hizmet eden PR'lar. |
| Anlamsız mesajlar (`fix`, `updating`) | Ne değiştiğini ve neden yapıldığını yaz. |
| `.gitignore` kullanmamak | `target/` veya `.env` dosyalarını hemen dışla. |

---

## 7. DevOps & CI Entegrasyonu

GitHub olayları (Push/PR) otomatik süreçleri tetikler. Örnek **GitHub Actions** iş akışı (`.github/workflows/ci.yml`):

```yaml
name: Java CI Build
on: [push, pull_request]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Set up JDK 17
        uses: actions/setup-java@v4
        with:
          distribution: 'temurin'
          java-version: '17'
      - name: Run Tests with Maven
        run: mvn test
```

---

> [!TIP]
> **Özet:** Git bir dosya saklama aracı değil, ekip koordinasyonunun teknik omurgasıdır. Kaliteli commit mesajları ve düzenli bir commit graph, projenin sürdürülebilirliğini sağlar.
