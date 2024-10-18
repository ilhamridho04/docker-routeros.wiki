# Membuat remote log menggunakan Ubuntu
## Install [Rsyslog](https://www.rsyslog.com/doc/index.html)
```sh
sudo apt-get install rsyslog
```
### Konfigurasi Rsyslog
```sh
sudo nano /etc/rsyslog.conf
```
#### Edit file rsyslog.conf sesuai kebutuhan, contoh :
```sh
#################
#### MODULES ####
#################

module(load="imuxsock") # provides support for local system logging
#module(load="immark")  # provides --MARK-- message capability

# provides UDP syslog reception
module(load="imudp")
input(type="imudp" port="514")

# provides TCP syslog reception
module(load="imtcp")
input(type="imtcp" port="514")

# provides kernel logging support and enable non-kernel klog messages
module(load="imklog" permitnonkernelfacility="on")

###########################
#### GLOBAL DIRECTIVES ####
###########################

#
# Use traditional timestamp format.
# To enable high precision timestamps, comment out the following line.
#
$ActionFileDefaultTemplate RSYSLOG_TraditionalFileFormat

# Filter duplicated messages
$RepeatedMsgReduction on

#
# Set the default permissions for all log files.
#
$FileOwner syslog
$FileGroup adm
$FileCreateMode 0640
$DirCreateMode 0755
$Umask 0022
$PrivDropToUser syslog
$PrivDropToGroup syslog

#
# Where to place spool and state files
#
$WorkDirectory /var/spool/rsyslog

#
# Include all config files in /etc/rsyslog.d/
#
$IncludeConfig /etc/rsyslog.d/*.conf
*.info;mail.none;authpriv.none;cron.none                /var/log/messages

mail.notice /var/log/amavis.log

#####################################
##### DYNAMIC LOGGING MIKROTIK ######
#####################################

# Create a template for dynamic log files based on the IP address of the sender
$template DynamicFile,"/var/log/mikrotik-%fromhost-ip%.log"

# Apply the template for any incoming log message
*.* ?DynamicFile

```
#### Restart Rsyslog
```sh
sudo systemctl restart rsyslog
```
#### Status Rsyslog
```sh
sudo systemctl status rsyslog
```

## Konfigurasi pada Mikrotik
#### Buat action remote dengan nama `rsyslog`
```sh
# contoh IP untuk rsyslog nya 172.17.0.1 (Ubuntu)
/system logging action add name="rsyslog" remote="172.17.0.1" target=remote
```
#### Tambahkan topic untuk log
```sh
# contoh saya akan menyimpan log system,info,account
/system logging add topics="system,info,account" action=rsyslog
/system logging add topics="hotspot,info,debug" prefix="->" action=rsyslog
/system logging add topics="pppoe,ppp,info,account" prefix="->" action=rsyslog
```
## Mengecek log
```sh
ls /var/log/
```
#### Contoh nama file log `mikrotik-192.168.88.1.log`
```sh
sudo tail -f /var/log/mikrotik-192.168.88.1.log
```
## Mengelola Rotasi Log
Untuk memastikan log tidak memenuhi disk, Anda bisa mengaktifkan rotasi log dengan menggunakan `logrotate`. Buat konfigurasi untuk folder log MikroTik di `/etc/logrotate.d/mikrotik`:
```sh
sudo nano /etc/logrotate.d/mikrotik
```
Tambahkan script berikut :
```sh
/var/log/mikrotik-*.log {
    # Rotasi log setiap hari
    daily
    # Abaikan jika file log tidak ada
    missingok
    # Simpan hingga 7 rotasi (7 hari)
    rotate 7
    # Kompres log setelah rotasi
    compress
    # Tunda kompresi sampai rotasi berikutnya
    delaycompress
    # Jangan rotasi log jika file kosong
    notifempty
    # Buat file baru dengan izin tertentu
    create 0640 syslog adm
    # Gunakan shared script antara semua file yang cocok dengan pola
    sharedscripts
    # Perintah yang dijalankan setelah rotasi log
    su syslog adm
    postrotate
        /usr/bin/systemctl restart rsyslog > /dev/null
    endscript
}

```
## Uji Konfigurasi `logrotate`
Anda bisa menguji apakah konfigurasi logrotate bekerja dengan baik tanpa benar-benar melakukan rotasi dengan menjalankan perintah berikut:
```sh
sudo logrotate -d /etc/logrotate.d/mikrotik
```
### Rotasi Manual
Jika Anda ingin memaksa logrotate untuk melakukan rotasi secara manual untuk pengujian, jalankan perintah ini:

```sh
sudo logrotate -f /etc/logrotate.d/mikrotik
```
## Memastikan `logrotate` Berjalan Otomatis
Secara default, `logrotate` dijalankan otomatis setiap hari oleh cron di sistem Anda. Pastikan bahwa cron job untuk `logrotate` diaktifkan dengan memeriksa file:

```sh
cat /etc/cron.daily/logrotate

```