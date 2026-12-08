# Snipe-IT Asset Management Lab

Ubuntu Server üzerinde Snipe-IT ile kurulmuş IT envanter ve zimmet (check-out / check-in) yönetimi laboratuvarı.

![Ubuntu](https://img.shields.io/badge/Ubuntu-26.04_LTS-E95420?logo=ubuntu&logoColor=white)
![Apache](https://img.shields.io/badge/Apache-2.4-D22128?logo=apache&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB-11.8-003545?logo=mariadb&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-8.5-777BB4?logo=php&logoColor=white)
![VMware](https://img.shields.io/badge/VMware-Workstation-607078?logo=vmware&logoColor=white)

> **Not:** Bu proje, kendi bilgisayarımda VMware Workstation üzerinde kurduğum **eğitim amaçlı bir laboratuvar ortamıdır**. Kullanıcılar, e-posta adresleri ve envanter kayıtları tamamen kurgusaldır; gerçek bir şirket verisi içermez.

---

## İçindekiler

- [Proje Amacı](#proje-amacı)
- [Kullanılan Teknolojiler](#kullanılan-teknolojiler)
- [Mimari](#mimari)
- [Yapılan Çalışmalar](#yapılan-çalışmalar)
- [Ekran Görüntüleri](#ekran-görüntüleri)
- [Öğrendiklerim](#öğrendiklerim)
- [İletişim](#iletişim)

---

## Proje Amacı

Bir kurumda donanım envanterinin (laptop, masaüstü, monitör vb.) kimde olduğunu, hangi lokasyonda bulunduğunu ve geçmişte kimlere zimmetlendiğini takip etmek IT destek ekiplerinin günlük işlerinden biridir. Bu projede açık kaynaklı **Snipe-IT** varlık yönetim sistemini sıfırdan bir Linux sunucuya kurarak şunları uygulamayı hedefledim:

- Linux sunucu üzerinde web uygulaması altyapısını (LAMP) kurmak ve yönetmek
- Veritabanı oluşturmak, yetkilendirmek ve güvenliğini sağlamak
- Kurumsal bir yapıyı (lokasyon, departman, kullanıcı) envanter sisteminde modellemek
- Varlıkların yaşam döngüsünü (oluşturma → zimmetleme → iade) uçtan uca yönetmek
- Kurulum sırasında karşılaşılan hataları analiz edip çözmek

---

## Kullanılan Teknolojiler

| Katman | Teknoloji |
|---|---|
| Sanallaştırma | VMware Workstation |
| İşletim sistemi | Ubuntu Server 26.04 LTS |
| Web sunucusu | Apache 2.4 |
| Veritabanı | MariaDB 11.8 |
| Uygulama dili | PHP 8.5 |
| Paket yöneticisi | Composer |
| Uygulama | Snipe-IT |

---

## Mimari

```
   Kullanıcı (Tarayıcı)
          │  HTTP
          ▼
 ┌──────────────────────────────────────┐
 │  Ubuntu Server 26.04 (VMware VM)     │
 │                                      │
 │   Apache 2.4  ──►  PHP 8.5           │
 │                      │               │
 │                  Snipe-IT            │
 │                      │               │
 │                  MariaDB 11.8        │
 └──────────────────────────────────────┘
```

---

## Yapılan Çalışmalar

### 1. Sunucu ve altyapı kurulumu
- VMware Workstation üzerinde Ubuntu Server 26.04 LTS sanal makinesi oluşturuldu
- Apache, MariaDB ve PHP kuruldu; servislerin `active (running)` ve `enabled` durumda olduğu `systemctl status` ile doğrulandı
- Ağ arayüzü `ip a` / `ifconfig` ile kontrol edildi

### 2. Veritabanı yapılandırması
- `mariadb-secure-installation` ile varsayılan güvenlik ayarları uygulandı (anonim kullanıcılar, test veritabanı, uzaktan root girişi)
- Snipe-IT için ayrı bir veritabanı (`utf8mb4` karakter seti) ve **yalnızca bu veritabanına yetkili** özel bir kullanıcı oluşturuldu (en az yetki prensibi)

### 3. Snipe-IT kurulumu
- Uygulama dosyaları `/var/www` altına alındı, bağımlılıklar Composer ile kuruldu
- `.env` yapılandırması yapıldı, uygulama anahtarı üretildi
- Web arayüzü üzerinden ilk kurulum ve yönetici hesabı tamamlandı

### 4. Kurumsal yapının modellenmesi
- **Lokasyonlar:** Merkez Ofis (İstanbul) ve bağlı lokasyonlar (Ankara, İzmir)
- **Departmanlar:** IT, Muhasebe, Satış, Yönetim
- **Kullanıcılar:** Farklı departman ve unvanlarda kurgusal kullanıcılar

### 5. Envanter ve zimmet yönetimi
- **Kategoriler:** Laptop, Desktop PC, Monitör
- **Asset kayıtları:** Asset tag, seri numarası, model ve kategori bilgileriyle oluşturuldu
- **Check-out:** Varlıklar kullanıcılara zimmetlendi
- **Check-in:** Zimmet iade alındı ve başka kullanıcıya yeniden atandı
- **Geçmiş takibi:** Dashboard'daki "Recent Activity" ve asset geçmişi üzerinden tüm hareketler izlendi

---

## Ekran Görüntüleri

### Servis ve altyapı doğrulaması

| Apache | MariaDB | PHP |
|---|---|---|
| ![Apache](Screenshots/apache-status.png) | ![MariaDB](Screenshots/mariadb-status.png) | ![PHP](Screenshots/php-version.png) |

### Snipe-IT arayüzü

**Giriş ekranı**

![Login](Screenshots/login-page.png)

**Dashboard ve son hareketler**

![Dashboard](Screenshots/dashboard.png)

**Kategoriler**

![Categories](Screenshots/categories.png)

**Departmanlar**

![Departments](Screenshots/departments.png)

**Lokasyonlar**

![Locations](Screenshots/locations.png)

**Varlıklar (zimmet durumu)**

![Assets](Screenshots/assets.png)

**Kullanıcılar**

![Users](Screenshots/users.png)

---

## Öğrendiklerim

- Linux'ta `sudo`, root ve normal kullanıcı yetkilendirme mantığı
- GRUB recovery mode ile kayıp şifre kurtarma
- `systemctl` ile servis yönetimi ve `active` / `enabled` farkı
- MariaDB'de veritabanı, kullanıcı ve yetki yönetimi; en az yetki prensibi
- Paket yöneticisinin (`apt`) işlem öncesi sunduğu özeti okumanın önemi
- Composer ve PHP eklenti bağımlılıklarının çalışma mantığı
- Envanter yönetiminde varlık yaşam döngüsü ve zimmet izlenebilirliği
- Sorun giderme: hata mesajını oku → nedeni bul → kaynağını çöz → belgele

---

## İletişim

**Can Görkem Ceyhan**
IT Helpdesk & Sistem Destek | İstanbul

- GitHub: [github.com/cangorkemceyhan](https://github.com/cangorkemceyhan)
- LinkedIn: [linkedin.com/in/cangorkemceyhan](https://www.linkedin.com/in/cangorkemceyhan)

