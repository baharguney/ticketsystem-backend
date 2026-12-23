# 🎫 Ticket Management System — Backend

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=spring-boot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=for-the-badge&logo=springsecurity&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)

Etiya **Young Exceeders Staj Programı** (xDSL ekibi) kapsamında **Team Lead** olarak geliştirdiğim **Ticket Management System** uygulamasının backend (RESTful API) ve yapay zeka sınıflandırma servisi reposudur.

---

## ✨ Özellikler

- **Kimlik Doğrulama & Yetkilendirme:** Spring Security ve **JWT** tabanlı güvenli kullanıcı girişi ve rol yönetimi.
- **Ticket Yönetimi (CRUD):** Destek taleplerinin oluşturulması, listelenmesi, güncellenmesi ve durum takibi.
- **AI Destekli Sınıflandırma:** Gelen talepleri `mDeBERTa-v3-base-mnli-xnli` modeli ile otomatik sınıflandıran **Python** servisi entegrasyonu.
- **İlişkisel Veri Yönetimi:** **MySQL** veritabanı üzerinde yapılandırılmış veri modeli.

---

## 🛠️ Kullanılan Teknolojiler

- **Java & Spring Boot** — REST API ve iş mantığı
- **Spring Security (JWT)** — Güvenlik ve token yönetimi
- **MySQL** — İlişkisel veritabanı
- **Python (`mDeBERTa-v3-base-mnli-xnli`)** — Otomatik ticket sınıflandırma servisi

---

## 🚀 Kurulum ve Çalıştırma

### 1. Veritabanı Ayarları
- MySQL sunucusunu başlatın ve veritabanını oluşturun.
- `src/main/resources/application.properties` dosyasındaki veritabanı bağlantı bilgilerini kendi ortamınıza göre güncelleyin.

### 2. Backend Uygulamasını Başlatma
```bash
./mvnw spring-boot:run
