# Ubuntu Sistem Kontrol Aracı

Bu proje, Ubuntu üzerinde temel sistem bilgilerini hızlıca görüntülemek için hazırlanmış basit bir Bash betiğidir.

## Gösterdiği Bilgiler

- Tarih ve saat
- Aktif kullanıcı
- Bilgisayar adı
- Disk kullanımı
- RAM kullanımı
- Yerel IP adresi

## Kullanım

Önce dosyaya çalıştırma izni verilir:

chmod +x system_check.sh

Ardından betik çalıştırılır:

./system_check.sh

## Kullanılan Komutlar

date, whoami, hostname, df -h, free -h, hostname -I

## Amaç

Bu çalışma, Linux terminal komutlarını kullanarak temel sistem kontrolleri yapmayı öğrenmek amacıyla hazırlanmıştır.
