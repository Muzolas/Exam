# DevOps Komut Rehberi (Bölüm 2-7)

Bu doküman, Bölüm 2 ile Bölüm 7 arasındaki tüm kritik **Git**, **Docker** ve **Jenkins** komutlarını teknik bir referans olarak sunar.

---

## 1. Git & GitHub (Bölüm 2)

### Temel Depo İşlemleri
| Komut | Açıklama |
| :--- | :--- |
| `git init` | Mevcut dizinde yeni bir Git deposu başlatır. |
| `git clone <url>` | Uzak depoyu yerel makineye kopyalar. |
| `git status` | Çalışma dizini ve staging alanındaki durumları listeler. |
| `git add <dosya>` | Belirli bir dosyayı staging alanına ekler. |
| `git add .` | Tüm değişiklikleri staging alanına ekler. |
| `git commit -m "<mesaj>"` | Staging alanındaki değişiklikleri yerel depoya kaydeder. |

### Dal (Branch) ve Entegrasyon
| Komut | Açıklama |
| :--- | :--- |
| `git checkout -b <dal-adi>` | Yeni bir dal oluşturur ve oraya geçer. |
| `git checkout <dal-adi>` | Var olan bir dala geçiş yapar. |
| `git merge <dal-adi>` | Belirtilen dalı mevcut dala birleştirir. |
| `git rebase <dal-adi>` | Mevcut dalın commitlerini hedef dalın üzerine taşır. |
| `git fetch origin` | Uzak depodaki değişiklikleri yerel referanslara çeker. |
| `git pull origin <dal>` | Uzak depodaki değişiklikleri çeker ve mevcut dala birleştirir. |
| `git push -u origin <dal>` | Yerel dalı uzak depoya gönderir ve takibi başlatır. |

---

## 2. Docker (Bölüm 4 & 6)

### İmaj Yönetimi
| Komut | Açıklama |
| :--- | :--- |
| `docker build -t <isim>:<etiket> .` | Mevcut dizindeki Dockerfile'dan imaj oluşturur. |
| `docker images` | Yerel makinedeki imajları listeler. |
| `docker pull <imaj>` | Registry'den (Docker Hub vb.) imaj çeker. |
| `docker rmi <imaj-id>` | Belirtilen imajı siler. |
| `docker tag <eski> <yeni>` | İmajı yeni bir isim/etiket ile işaretler. |

### Konteyner Operasyonları
| Komut | Açıklama |
| :--- | :--- |
| `docker run -d --name <isim> -p 80:80 <imaj>` | Arka planda (detached) konteyner başlatır ve port yönlendirir. |
| `docker ps` | Çalışan konteynerleri listeler. |
| `docker ps -a` | Tüm konteynerleri (durmuşlar dahil) listeler. |
| `docker logs -f <isim>` | Konteyner loglarını canlı olarak izler. |
| `docker exec -it <isim> sh` | Çalışan konteyner içine kabuk (shell) bağlantısı yapar. |
| `docker stop <isim>` | Çalışan konteyneri durdurur. |
| `docker rm <isim>` | Durmuş bir konteyneri sistemden siler. |

### Ağ ve Veri (Network & Volume)
| Komut | Açıklama |
| :--- | :--- |
| `docker network create <ag-adi>` | Konteynerler arası iletişim için ağ oluşturur. |
| `docker volume create <hacim-adi>` | Kalıcı veri depolama için hacim oluşturur. |
| `docker inspect <isim>` | Konteyner veya imaj hakkında detaylı JSON bilgisi döner. |

### Docker Compose (Bölüm 4 & 6)
| Komut | Açıklama |
| :--- | :--- |
| `docker compose up -d` | `compose.yaml` dosyasındaki tüm servisleri arka planda başlatır. |
| `docker compose down` | Tüm servisleri durdurur ve ağları siler. |
| `docker compose logs -f` | Tüm servislerin loglarını birleşik olarak izler. |

---

## 3. Jenkins & CI (Bölüm 3, 5, 6, 7)

### Jenkinsfile Temel Adımları (Groovy)
| Fonksiyon | Açıklama |
| :--- | :--- |
| `checkout scm` | Jenkins job'ına bağlı olan depoyu çeker. |
| `sh '<komut>'` | Shell komutu çalıştırır. |
| `junit '**/target/*.xml'` | Test raporlarını toplar ve arayüzde gösterir. |
| `archiveArtifacts artifacts: 'target/*.jar'` | Build çıktılarını (artefakt) saklar. |
| `deleteDir()` | Workspace temizliği yapar. |

### Maven Komutları (Jenkins İçinde Kullanılan)
| Komut | Açıklama |
| :--- | :--- |
| `mvn -B clean package` | Projeyi temizler ve derleyip paketler (Batch modunda). |
| `mvn test` | Birim testlerini çalıştırır. |
| `mvn -DskipTests package` | Testleri atlayarak paketleme yapar. |

---

## 4. Webhook & Otomasyon (Bölüm 7)

### Ngrok (Local Webhook Testi)
| Komut | Açıklama |
| :--- | :--- |
| `ngrok http 8080` | Yerel 8080 portunu internete güvenli bir tünel ile açar. |

---

## Önemli Notlar
*   **Staging vs Production:** Deployment süreçlerinde (Bölüm 6) artifact isolation (ayrılmış artefakt) ilkesi gereği imaj bir kez build edilir ve her iki ortamda sadece parametreleri değiştirilerek kullanılır.
*   **Güvenlik:** Dockerfile içinde asla şifre (`ENV PASSWORD=...`) bırakılmamalı, Jenkins'te `Credentials Store` kullanılmalıdır.
