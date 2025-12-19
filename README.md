# Güzellik Merkezi Yönetim Sistemi

Güzellik merkezlerinde çalışan uzman ve müşterilerin kayıtlarını yöneten masaüstü veritabanı uygulaması. Manuel kayıt yönetiminden kaynaklanan hataları ortadan kaldırmak ve randevu çakışmalarını önlemek için geliştirilmiştir.

## Proje Hakkında

Bu sistem, güzellik merkezlerinin günlük operasyonlarını kolaylaştırmak amacıyla tasarlanmış kapsamlı bir yönetim uygulamasıdır. Veritabanı normalizasyon ilkelerine uygun olarak (1NF, 2NF, 3NF) geliştirilmiştir.

## Özellikler

- **Tam CRUD İşlemleri**: Müşteri, uzman ve randevu kayıtlarının eklenmesi, silinmesi ve güncellenmesi
- **Randevu Durumu Takibi**: Trigger kullanılarak otomatik durum güncellemeleri
- **Otomatik Şifre Atama**: Sisteme yeni eklenen uzmanlara prosedür destekli otomatik şifre oluşturma
- **Dinamik Raporlama**: Fonksiyon destekli takip sistemi ile:
  - İçinde bulunulan ay ve önceki aydaki toplam randevu sayısı
  - Aylık ve yıllık toplam kazanç takibi
- **Çakışma Kontrolü**: Aynı gün, aynı saatte bir uzmana birden fazla randevu atamasını engelleme
- **İlişkisel Veri Yönetimi**: PostgreSQL ile güçlü ve ölçeklenebilir veri yapısı

## Kullanılan Teknolojiler

- **C#** - Programlama dili
- **Windows Forms** - Masaüstü uygulama arayüzü
- **PostgreSQL** - Veritabanı yönetim sistemi
- **Visual Studio** - Geliştirme ortamı

## Veritabanı Özellikleri

- **Trigger**: Randevu durumlarının otomatik güncellenmesi
- **Prosedür**: Yeni uzman kaydında otomatik şifre üretimi
- **Fonksiyon**: Dinamik raporlama ve hesaplama işlemleri
- **Normalizasyon**: 1NF, 2NF ve 3NF standartlarına uygun tasarım

## Ekran Görüntüleri

![Giris Ekrani](screenshots/girisEkrani.png)
![Loading Ekrani](screenshots/loadingEkrani.png)
![Ana Ekran](screenshots/anasayfa.png)
