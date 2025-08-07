# 🚀 Install Nextcloud di TrueNAS Core (Tanpa VNET Jail)

Panduan lengkap installasi **Nextcloud** dalam **jail non-VNET** di **TrueNAS Core**.

---

## 🧱 1. Cek Nama NIC Utama

```sh
ifconfig
```

Cari interface dengan IP TrueNAS kamu, misalnya `em0`, `vtnet0`, `re0`, dll.  
Contoh:
```
re0: inet 192.168.20.20 ...
```

---

## 🧱 2. Buat Jail Baru Tanpa VNET

Misal IP jail: `192.168.20.150`

```sh
iocage create -r 13.4-RELEASE -n nextcloud-jail \
ip4_addr="re0|192.168.20.150/24" \
defaultrouter="192.168.20.1" vnet="off" boot="on"
```

---

## 🔌 3. Jalankan dan Masuk ke Jail

```sh
iocage start nextcloud-jail
iocage console nextcloud-jail
```

---

## 💻 4. Install Dependensi di Dalam Jail

```sh
pkg update
pkg install -y apache24 mysql80-server php82 php82-mysqli php82-pdo php82-pdo_mysql \
php82-mbstring php82-curl php82-gd php82-intl php82-xml php82-zip php82-zlib \
php82-opcache php82-iconv php82-fileinfo php82-simplexml php82-session \
php82-dom php82-exif
```

---

## ⚙️ 5. Konfigurasi MySQL

Aktifkan MySQL saat boot:

```sh
sysrc mysql_enable=YES
```

---

## 🔧 6. Jalankan MySQL & Buat DB Nextcloud

```sh
service mysql-server start
service mysql-server status
# Jika gagal:
# /usr/local/etc/rc.d/mysql-server onestart
```

Amankan instalasi & buat database:

```sh
mysql_secure_installation
mysql -u root -p
```

Lalu masukkan:

```sql
CREATE DATABASE nextcloud;
CREATE USER 'ncuser'@'localhost' IDENTIFIED BY 'passwordku';
GRANT ALL PRIVILEGES ON nextcloud.* TO 'ncuser'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

> 🔐 Ganti `ncuser` dan `passwordku` sesuai preferensimu.

---

## 🔧 7. Install Apache dan Modul PHP

```sh
pkg install -y apache24 mod_php82
sysrc apache24_enable=YES
service apache24 start
```

Aktifkan modul PHP di Apache:

```sh
echo 'LoadModule php_module libexec/apache24/libphp.so' >> /usr/local/etc/apache24/httpd.conf
echo 'AddHandler application/x-httpd-php .php' >> /usr/local/etc/apache24/httpd.conf
echo 'DirectoryIndex index.php index.html' >> /usr/local/etc/apache24/httpd.conf
```

---

## 🛠️ 8. Konfigurasi Apache

Edit file konfigurasi:

```sh
nano /usr/local/etc/apache24/httpd.conf
```

Pastikan baris berikut tidak dikomentari:

```
LoadModule php_module libexec/apache24/libphp.so
AddHandler application/x-httpd-php .php
DirectoryIndex index.php index.html
```

Tambahkan di akhir file:

```apache
<VirtualHost *:80>
    ServerName 192.168.20.150
    DocumentRoot "/usr/local/www/nextcloud"

    <Directory "/usr/local/www/nextcloud">
        AllowOverride All
        Require all granted
        Options FollowSymLinks MultiViews
    </Directory>
</VirtualHost>
```

---

## 🔄 9. Jalankan Apache dan Siapkan Folder

```sh
service apache24 start
chown -R www:www /usr/local/www/nextcloud
```

---

## 🔽 10. Download dan Setup Nextcloud

```sh
pkg install -y wget unzip
cd /usr/local/www
wget https://download.nextcloud.com/server/releases/latest.zip
unzip latest.zip
mv nextcloud/* . && mv nextcloud/.* . 2>/dev/null
rm -rf nextcloud latest.zip
chown -R www:www /usr/local/www
service apache24 restart
```

---

## 🌐 Akses dari Browser

Buka:  
[http://192.168.20.150](http://192.168.20.150)

Isi form:
- **Database**: `nextcloud`
- **Username**: `ncuser`
- **Password**: `passwordku`
- **Host**: `localhost`

---

## ✅ Selesai!

Nextcloud siap digunakan 🎉  
Pastikan untuk **backup secara berkala** dan gunakan password yang kuat!
