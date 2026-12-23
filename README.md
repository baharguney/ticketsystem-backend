# 🎫 Ticket Management System — Backend & AI Sınıflandırma Servisi

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=spring-boot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-JWT-6DB33F?style=for-the-badge&logo=springsecurity&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white)

Bu repo, **Etiya Young Exceeders Staj Programı** (xDSL ekibi) kapsamında **Yazılım Mühendisliği Stajyeri** olarak geliştirdiğim **Ticket Management System** projesinin **Spring Boot RESTful API** katmanını ve destek taleplerini otomatik kategorize eden **Python tabanlı yapay zeka servisini** içerir.

---

## 🎯 Projenin Amacı ve Mimarisi

Müşteri destek taleplerinin (ticket) manuel olarak okunup ilgili birimlere yönlendirilmesi zaman alıcıdır. Bu sistemde:
1. **Spring Boot Backend:** Kullanıcı yönetimi, kimlik doğrulama, rol bazlı yetkilendirme ve ticket yaşam döngüsünü (CRUD) yönetir.
2. **MySQL Veritabanı:** Kullanıcılar, roller ve ticket kayıtlarını ilişkisel yapıda saklar.
3. **Python AI Servisi:** Gelen ticket metnini **`mDeBERTa-v3-base-mnli-xnli`** modeliyle analiz ederek sıfır-atışlı (zero-shot) sınıflandırma yapar ve uygun kategoriyi tahmin eder.
4. **Angular Frontend (Ayrı Repo):** Tüm bu uç noktalara JWT token ile güvenli istekler göndererek kullanıcı arayüzünü sunar.

---

## 🛠️ Kullanılan Teknolojiler ve Kütüphaneler

| Katman | Teknoloji / Kütüphane | Kullanım Amacı |
| :--- | :--- | :--- |
| **Backend Çatısı** | Java, Spring Boot | RESTful API geliştirme ve iş mantığı |
| **Güvenlik** | Spring Security, JWT (JSON Web Token) | Kimlik doğrulama, token üretimi/doğrulama ve rol bazlı yetkilendirme |
| **Veritabanı** | MySQL, MySQL Workbench | İlişkisel veri saklama, şema yönetimi ve sorgulama |
| **AI Servisi** | Python, `mDeBERTa-v3-base-mnli-xnli` | Ticket metinlerinin otomatik kategori/etiket tahmini |
| **API Testi** | Postman | Uç noktaların (endpoint) test edilmesi, JWT token ile korumalı istek doğrulama |
| **Mikroservis Çalışması** | Docker Desktop (WSL 2), Apache Cassandra | Staj kapsamında incelenen ek `account-service` mikroservis mimarisi |

---

## ✨ Öne Çıkan Özellikler

- **JWT Tabanlı Güvenli Giriş:** Kullanıcı giriş yaptığında sunucu tarafından imzalı bir JWT token üretilir; korumalı tüm API istekleri `Authorization: Bearer <token>` başlığı üzerinden doğrulanır.
- **Ticket Yaşam Döngüsü Yönetimi:** Talep oluşturma, listeleme, detay görüntüleme, güncelleme ve durum takibi işlemleri REST standartlarına uygun olarak yapılandırılmıştır.
- **Otomatik Kategori Tahmini:** Python servisi, Türkçe ve çok dilli metinlerde yüksek başarı gösteren `mDeBERTa-v3-base-mnli-xnli` modeli ile ticket içeriklerini sınıflandırır.
- **Katmanlı Mimari:** Controller, Service, Repository ve Model/DTO katmanları birbirinden ayrılarak temiz ve sürdürülebilir bir kod yapısı oluşturulmuştur.

---

## 🧪 Postman ile API Test Süreci

Frontend entegrasyonu öncesinde ve geliştirme aşamasında tüm REST uç noktaları **Postman** üzerinden doğrulanmıştır:
1. **Kimlik Doğrulama Testleri:** Kayıt ve giriş (`login`) istekleri gönderilerek dönen **JWT token** yanıtı doğrulandı.
2. **Yetkilendirme Kontrolü:** Korumalı ticket uç noktalarına token olmadan ve geçerli `Bearer Token` eklenerek istek atıldı; `401 Unauthorized` / `403 Forbidden` ve başarılı `200 OK` senaryoları test edildi.
3. **CRUD Doğrulaması:** JSON gövdesiyle (request body) yeni ticket oluşturma (`POST`), listeleme (`GET`), güncelleme (`PUT`/`PATCH`) ve silme (`DELETE`) işlemleri MySQL Workbench üzerinden veritabanı kayıtlarıyla çapraz kontrol edildi.
4. **AI Servisi Entegrasyonu:** Örnek destek talebi metinleri gönderilerek dönen kategori tahminleri incelendi.

---

## 🚀 Kurulum ve Çalıştırma

### 1. Veritabanı (MySQL)
- MySQL sunucusunu başlatın ve proje veritabanını oluşturun.
- `src/main/resources/application.properties` dosyasındaki veritabanı adresi, kullanıcı adı ve şifre alanlarını kendi yerel ortamınıza göre düzenleyin.

### 2. Backend (Spring Boot)
```bash
./mvnw spring-boot:run
