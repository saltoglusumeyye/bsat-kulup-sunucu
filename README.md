# Bilişim Kulübü Sunucusu

**Hazırlayan:** Sümeyye Saltoğlu  
**Ders:** Bilişim Sistemleri Altyapı ve Teknolojileri  
**Port:** 8040  
**İşletim Sistemi:** Ubuntu (WSL)

## Proje Hakkında

Bu projede Bilişim Kulübü duyurularını yayınlamak amacıyla
Nginx kullanılarak bir web sunucusu kurulmuştur.

## Yapılan İşlemler

### Adım 1 – Makineyi Tanıma
Bilgisayarın RAM, disk, işlemci çekirdeği ve ağ bilgileri
komutlar kullanılarak incelendi. Sonuçlar kanitlar klasörüne kaydedildi.

### Adım 2 – Kulüp Klasörü
Kulüp grubu oluşturuldu. Kullanıcı bu gruba eklendi.
/srv/kulup klasörü oluşturularak sahiplik ve izinleri ayarlandı.

### Adım 3 – Web Sunucusu
Nginx kuruldu. Web sunucusu 8040 portunda çalışacak
ve sistem açıldığında otomatik başlayacak şekilde ayarlandı.

### Adım 4 – Duyuru Betiği
Duyurular duyurular.txt dosyasına yazıldı.
duyuru.sh betiği ile HTML sayfası otomatik oluşturuldu.
Cron kullanılarak betiğin her 5 dakikada bir çalışması sağlandı.

### Adım 5 – Ağ Kontrolü
8040 portunun dinlediği kontrol edildi.
curl ile HTTP isteği gönderildi ve 200 OK yanıtı alındı.
Web sayfası tarayıcı üzerinden test edildi.

### Adım 6 – Günlükler
Nginx servis ve erişim günlükleri incelendi.
Son kayıtlar kanıt dosyasına kaydedildi.

### Adım 7 – Yedekleme
Kulüp klasörü tar.gz biçiminde sıkıştırılarak yedeklendi.
Arşivin içeriği kontrol edildi.

## Yapay Zekâ Kullanımı

Bu projede ChatGPT'den Linux komutlarını anlamak,
kurulum adımlarında rehberlik almak ve karşılaşılan
sorunları çözmek amacıyla destek alınmıştır.
Komutlar Ubuntu ortamında tarafımdan çalıştırılmış
ve sonuçları kontrol edilmiştir.
