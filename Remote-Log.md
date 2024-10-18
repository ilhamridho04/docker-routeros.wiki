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
* IP mikrotik `172.17.0.4`
* Nama file log `/var/log/mikrotik.log`
```sh
#################
#### MODULES ####
#################

module(load="imuxsock") # provides support for local system logging
#module(load="immark")  # provides --MARK-- message capability

# provides UDP syslog reception
#module(load="imudp")
#input(type="imudp" port="514")

# provides TCP syslog reception
# provides UDP syslog reception
module(load="imudp")
input(type="imudp" port="514")
:fromhost-ip,isequal,"172.17.0.4" /var/log/mikrotik.log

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
/system logging action add name="rsyslog" remote="172.17.0.1" target=remote
```
#### Tambahkan topic untuk log
```sh
# contoh saya akan menyimpan log system,info,account
/system logging add topics="system,info,account" action=remote
```
## Mengecek log
```sh
sudo tail -f /var/log/mikrotik.log
```