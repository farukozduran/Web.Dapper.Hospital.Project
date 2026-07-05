# Hospital & Appointment Management API (Dapper)
Bu proje, **.NET 10 Web API** üzerinde geliştirilmiş, veri erişim katmanında **Dapper (Micro-ORM)** kullanılan, Code-First mantığıyla tasarlanmış "Hastane ve Randevu Yönetim Sistemi" projesidir. 
Projenin temel mimari yaklaşımı gereği, tablolar arasında **hiçbir Foreign Key (ilişki) bulunmamaktadır**. Tüm veriler bağımsız tablolar halinde tutulmakta ve eşleştirmeler ID yerine düz metin (string) alanlar üzerinden yürütülmektedir.
## 🚀 Teknolojiler ve Mimari
* **Framework:** .NET 10.0
* **Mimari:** N-Tier Architecture (API, Data, Entity Katmanları)
* **ORM:** Dapper
* **Veritabanı:** Microsoft SQL Server
* **Dokümantasyon:** Swagger (OpenAPI)
* **Design Pattern:** Repository Pattern & Dependency Injection (DI)
## 📁 Proje Yapısı
Çözüm (Solution) üç ana katmandan oluşmaktadır:
1. **`Web.Dapper.Hospital.Project.Entity`**: Veritabanı tablolarına karşılık gelen saf (POCO) C# modellerini barındırır.
2. **`Web.Dapper.Hospital.Project.Data`**: Veritabanı bağlantılarını (IConfiguration ile) ve Dapper kullanarak CRUD operasyonlarını yöneten Repository arayüzleri ve sınıfları bulunur.
3. **`Web.Dapper.Hospital.Project.API`**: İstemcilere veri sunan Controller sınıflarını (RESTful Uç Noktaları), Swagger yapılandırmasını ve Dependency Injection (DI) container ayarlarını içerir.
## 🗄️ Veritabanı Modelleri
Sistemde tamamen birbirinden bağımsız 4 ana tablo mevcuttur:
* **Hospital (Hastane):** Hastane bilgilerini (Ad, Şehir, Adres, Telefon) tutar.
* **Doctor (Doktor):** Doktor profillerini (Ad, Branş, Aktiflik ve hizmet verdiği hastanenin string adını) tutar.
* **Patient (Hasta):** Hasta kayıtlarını (TC Kimlik, Ad, Doğum Tarihi) barındırır.
* **Appointment (Randevu):** Randevu hareketlerini tutar. (*Doktor adı, hasta adı ve hastane adı ID ile bağlanmak yerine bağımsız düz metin olarak kaydedilir.*)
> 💡 **Not:** `Patient` ve `Appointment` işlemlerinin (Ekleme, Güncelleme, Silme, Okuma) tamamı veritabanındaki **Stored Procedure**'lar üzerinden çalışacak şekilde Dapper tarafında konfigüre edilmiştir. `Hospital` ve `Doctor` işlemlerinde parametrik Inline SQL komutları kullanılmıştır.
