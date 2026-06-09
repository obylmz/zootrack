# ZooTrack - Hayvanat Bahçesi Hayvan Takip Sistemi

ZooTrack, Hayvanat Bahçesi yöneticilerinin ve bakıcılarının, hayvanların envanterini, sağlık durumlarını, kaldıkları kafesleri ve beslenme planlarını takip etmesini sağlayan modern, web tabanlı bir otomasyon sistemidir.

## Proje Özellikleri

- **Güvenli Kullanıcı Kayıt & Giriş**: Şifreler `password_hash()` (bcrypt) ile şifrelenir ve oturum yönetimi PHP `sessions` ile gerçekleştirilir.
- **Dinamik İstatistik Dashboard'u**: Toplam kayıtlı hayvan, sağlıklı, hasta, tedavi altındaki ve karantinadaki hayvan sayıları dinamik kartlarda gösterilir.
- **Kapsamlı Hayvan CRUD İşlemleri**:
  - **Hayvan Ekleme**: İsim, tür, yaş, cinsiyet, kafes no, sağlık durumu, beslenme takvimi, notlar ve opsiyonel görsel yükleme.
  - **Hayvan Listeleme & Filtreleme**: Tüm hayvanların grid kartlar halinde listelenmesi. Tür, sağlık durumu ve metin arama (isim/tür/kafes) ile anlık filtreleme.
  - **Hayvan Güncelleme**: Bilgilerin ve görselin güncellenmesi (eski görseller sunucudan otomatik silinir).
  - **Hayvan Silme**: Güvenli silme onay modalı ve kayıtla ilişkili görselin sunucudan otomatik temizlenmesi.
- **Responsive Tasarım**: Bootstrap 5 ve özel CSS ile her ekran boyutu (mobil, tablet, masaüstü) ile uyumlu, modern zümrüt yeşili doğa temalı arayüz (Glassmorphism kartları).

## Kullanılan Teknolojiler

- **Backend**: Pure PHP (Yalın PHP 8.x) - Herhangi bir harici kütüphane veya framework kullanılmamıştır.
- **Database**: MySQL / MariaDB (PDO Sürücüsü)
- **Frontend**: HTML5, Vanilla CSS3 (Kişiselleştirilmiş Tasarım), Bootstrap 5 (Styling kütüphanesi), Bootstrap Icons

## Kurulum ve Çalıştırma

1. Proje dosyalarını yerel web sunucunuzun (XAMPP, WampServer vb.) `htdocs` veya `www` klasörüne (örneğin `/zootrack` adında bir alt klasöre) kopyalayın.
2. MySQL sunucunuzun çalıştığından emin olun.
3. `config.php` dosyasını açarak veritabanı bağlantı bilgilerinizi düzenleyin (Varsayılan: `localhost`, kullanıcı `root`, şifre boş).
4. Tarayıcınızda `http://localhost/zootrack/login.php` adresine gidin. Veritabanı (`zootrack_db`) ve tablolar (`users`, `animals`) sisteme ilk girişte otomatik olarak oluşturulacaktır. Dilerseniz manuel kurulum için `db.sql` dosyasını veritabanınızda içe aktarabilirsiniz.

---

## Ekran Görüntüleri

### 1. Giriş Sayfası (Login)
<img width="596" height="600" alt="image" src="https://github.com/user-attachments/assets/9194de0a-3c55-495b-9a6e-28e04f2f6ca7" />

### 2. Yönetim Paneli (Dashboard / Liste)
<img width="1919" height="227" alt="image" src="https://github.com/user-attachments/assets/fed5369e-deca-4739-94bf-1676ba8ccdcb" />


---

## Proje Tanıtım Videosu

Projenin özelliklerini, kod yapısını ve çalışmasını anlatan tanıtım videosuna aşağıdaki bağlantıdan ulaşabilirsiniz:

https://youtu.be/x-FLN_oyF8w

Projemizin Web Site Linki: http://95.130.171.20/~st23360859067/login.php
