# Kısa Cevap Soruları

## Soru 1
Git'te branching nedir? Farklı branch türlerini açıklayın ve neden kullanılır?

**Örnek Cevap:** Branch, ana daldan ayrılan paralel çalışma hattıdır. Feature branch (özellik geliştirme için), hotfix branch (hızlı düzeltme için), main/master branch (ana üretim dalı) gibi türleri vardır. Paralel çalışma, çatışmaları önlemek ve kod kalitesini korumak için kullanılır.

## Soru 2
Merge ve rebase arasındaki fark nedir? Hangi durumda hangisini tercih edersiniz?

**Örnek Cevap:** Merge, iki dalı yeni bir commit ile birleştirir ve geçmiş korunur; rebase, commit'leri yeni temel üzerine taşır ve doğrusal geçmiş üretir. Paylaşılan dallarda merge, yerel çalışmada rebase tercih edilir.

## Soru 3
Jenkins'te pipeline nedir? Declarative ve Scripted pipeline arasındaki farkı açıklayın.

**Örnek Cevap:** Pipeline, build/test/deploy aşamalarını tanımlayan iş akışıdır. Declarative, yapılandırılmış ve basit; Scripted, Groovy koduyla esnek ve karmaşık işler için kullanılır.

## Soru 4
Docker konteyner nedir? Sanal makineden farkı nedir?

**Örnek Cevap:** Konteyner, işletim sistemi çekirdeğini paylaşan izole süreç ortamıdır. Sanal makineden daha hafif, hızlı ve kaynak verimli; çünkü tam OS içermez.

## Soru 5
CI/CD'de Continuous Delivery ve Continuous Deployment arasındaki fark nedir?

**Örnek Cevap:** Continuous Delivery, build sonrası dağıtıma hazır tutar ama production geçişi manuel onay gerektirir; Continuous Deployment, otomatik production geçişi yapar. Yüksek güven gerektiren projelerde Delivery tercih edilir.

## Soru 6
GitHub pull request'te inceleme süreci nasıl yapılır?

**Örnek Cevap:** Pull request açılır, inceleyiciler yorum yapar, değişiklikler gözden geçirilir, onay sonrası merge edilir. Bu süreç kalite kontrolü sağlar.

## Soru 7
Jenkins'te job ve pipeline farkı nedir?

**Örnek Cevap:** Job, tek bir görev için; pipeline, çok aşamalı iş akışı için kullanılır. Pipeline, Declarative veya Scripted olarak tanımlanır.

## Soru 8
Docker volumes'un amacı nedir?

**Örnek Cevap:** Volumes, konteyner verilerini kalıcı olarak saklar ve konteyner yeniden başlatıldığında veri kaybını önler.

## Soru 9
CI/CD hattında test aşamasının önemi nedir?

**Örnek Cevap:** Test aşaması, kodun çalışabilirliğini ve kalitesini doğrular, hataları erken yakalar ve production'a güvenilir kod gönderir.

## Soru 10
Deployment ortamları (local, staging, production) arasındaki fark nedir?

**Örnek Cevap:** Local, geliştirici ortamı; staging, test ortamı; production, canlı ortam. Her ortam farklı yapılandırma ve güvenlik gerektirir.</content>
<parameter name="filePath">c:\Users\Beishang\Desktop\YMG 2\kisa-cevap.md