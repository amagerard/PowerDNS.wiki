  
[Home](../../TemplateVM/wiki/home)  
### RedHat10/Powerdns  
|[1- Network](./101Network)|[2- Pdns](./102Pdns)|[3- Mariadb](./103Mariadb)|[4- PowerAdmin](./104Poweradmin)|[5- PdnsRecursor](./105PdnsRecursor)|[6- Selinux](./106Selinux)|  
|:---|:---|:---|:---|:---|:---|  
|[7- GnomeShell](./107GnomeShell)|[8-Synoptic](./108Synoptic)|[09-ManageDns](./109ManageDns)|10-Troubleshoots|[11-Adguardhome](./111Adguardhome)|  
  
  
# 10 Troubleshoots.  
## 10.7 November 22,2026 Redhat 10.3.  
New installation.  
- Redhat 10.3  
- Mariadb 12.3.4  
- pdns  5.0.7-1  
- pdns-recursor 5.4.9-1  
- PHP 8.6  
- Poweradmin 4.4.3  
- AdGuarHome 1.0.0  
  
What has changed:  
nginx:  
- mldsa-65 certificate  
- configuration http and https  
  
pdns-redirector:  
- YAML configuration  
  
Poweradmin:  
- management via a web interface  
  
## 10.6 July 12,2026 RedHat 10.  
Update to 10.2 RedHat.  
Pdns-recursor exist in the epel10 repositories.  
  
The procedure allows you to update:  
- Redhat 10.0 to 10.2  
- Mariadb 12.0.2 to  12.3.2-1  
- pdns  4.9.8.1  to  5.0.6-1  
- pdns-recursor 5.3.0 to  5.4.3-1  
- PHP 8.4.13 to  8.4.23-1  
- Poweradmin 4.0.1  
  
Follow procedure 10.4, except for:  
- Poweradmin  
  
Remi's version is remi-release-10.1-3.el10.  
  
## 10.5 September 26,2025 RedHat 10.  
Installation from the RedHat 10 template.  
Pdns-recursor does not exist in the epel10 repositories.  
Pdns-recursor 5.3 is an unfinished version.  
If you want to import your database from RedHat 9 to RedHat 10,Poweradmin 4.0.1,  
please first migrate Poweradmin 3.9 to 4.0.1 RedHat 9.  
  
## 10.4 Updated September 22, 2025 (with nginx).  
This follows a preceding installation with a  VM Template RedHat 9.5  
The procedure allows you to update:  
- Redhat 9.5 to 9.6  
- Mariadb  11.5.2 to 12.0.2  
- pdns  4.8.4  to 4.8.4-1  
- pdns-recursor 4.8.9.1  
- PHP 8.3.11  to 8.4.12  
- Poweradmin 3.8.1 to 4.0.1  
  
__Warnings__  
You absolutely must back up your database.  
The best thing to do is to back up your VM.  
The new version of PowerAdmin 4.0.1 requires database modifications.  
  
  
###  10.4.1 Disable all services.  
```  
systemctl disable mariadb  
systemctl disable pdns  
systemctl disable pdns-recursor  
systemctl disable php-fpm  
systemctl disable nginx  
```  
### 10.4.2 Selinux permissive.  
`vi /etc/crontab`  
```  
@reboot root setenforce 0  
```  
### 10.4.3 Put Cloudflare DNS.  
`vi /etc/resolv.conf`  
`name server  1.1.1.1 `  
### 10.4.4 Uninstall MariaDB-server.  
`dnf remove MariaDB-server`  
### 10.4.5 Uninstall PHP.  
`dnf remove php-common php-pdo php-cli php-fpm php-mbstring php-opcache php-xml php  php-mysqlnd php-gd php-intl`  
### 10.4.6 Move  poweradmin.  
`mv /var/www/html/poweradmin /var/www/html/poweradmin_old`  
  
### 10.4.7 Update to RedHat 9.6.  
Before removing old kernel.  
` rpm -qa | grep kernel-core`  
Purge old packages.  
`dnf clean all`  
Check your subscription.  
`subscription-manager list`  
Update Redhat.  
`dnf update`  
Restart DNS1.  
`reboot`  
  
### 10.4.8 Put Cloudflare DNS.  
`vi /etc/resolv.conf`  
`name server  1.1.1.1 `  
  
### 10.4.9 Update MariaDB.  
`curl -LsS https://r.mariadb.com/downloads/mariadb_repo_setup |  bash`  
### 10.4.10 Update all packages.  
`dnf update`  
  
### 10.4.11 Install MariaDB.  
`dnf install MariaDB-server`  
`systemctl start mariadb`  
`mariadb-upgrade -u  root -p`  
All is "OK".  
### 10.4.12 Update  your dns.  
Change 1.1.1.1  to `<IP DNS1>`  
`vi /etc/resolv.conf`  
`name server <IP DNS1> `  
### 10.4.13 Start pdns.  
`systemctl start pdns`  
View status pdns.  
`systemctl status pdns`  
Open another terminal console.  
`journalctl -f `  
Show any errors.  
Ckeck  zone.  
`pdnsutil list-zone ol26modk.com`  
### 10.4.14 Start pdns-recursor.  
`systemctl start pdns-recursor`  
View by nslookup.  
`nslookup dns1.ol26modk.com`  
`nslookup google.com`  
### 10.4.15 Install php.  
PHP installation from the remi repository.  
`dnf install http://fr2.rpmfind.net/linux/remi/enterprise/remi-release-9.5.rpm`  
Choose php version 8.4  
PHP module flow reset.  
`dnf module reset php`  
Enable PHP module stream: REMI-8.4.  
`dnf module enable php:remi-8.4`  
Install php packages.  
`dnf install php-common php-pdo php-cli php-fpm php-mbstring php-opcache php-xml php  php-mysqlnd php-gd php-intl`  
Start the php-fpm service.  
`systemctl start php-fpm`  
### 10.4.16 Replace php configuration for nginx.  
- You must do :  
Change apache  by nginx .  
  
`vi /etc/php-fpm.d/www.conf`  
```  
user : nginx  
group : nginx  
```  
`cd /var/lib/php`  
  
`chgrp -R nginx opcache`  
`chgrp -R nginx  session`  
`chgrp -R nginx wsdlcache`  
`systemctl restart php-fpm`  
  
`systemctl restart nginx`  
### 10.4.17 Install latest poweradmin - 4.0.1  
`cd /opt`  
`wget https://github.com/poweradmin/poweradmin/archive/refs/tags/v4.0.1.tar.gz`  
`tar xvzf v4.0.1.tar.gz`  
`cp -R /opt/poweradmin-4.0.1 /var/www/html/`  
`mv /var/www/html/poweradmin-4.0.1 /var/www/html/poweradmin`  
`chown -R nginx:nginx /var/www/html/poweradmin`  
  
Move file install.  
`mv /var/www/html/poweradmin/install /var/www/html/poweradmin/backup`  
  
Copy your config.inc.php old version poweradmin.  
`mkdir /var/www/html/poweradmin/inc`  
`cp /var/www/html/poweradmin_old/inc/config.inc.php  /var/www/html/poweradmin/inc/config.inc.php`  
`chown -R nginx:nginx /var/www/html/poweradmin/`  
  
Create a new `config/settings.php` file.  
`cd /var/www/html/poweradmin`  
`php config/migrate-config.php`  
  
Update the database.  
`cd /var/www/html/poweradmin`  
`mariadb -u root -p powerdns < sql/poweradmin-mysql-update-to-3.9.0.sql`  
`mariadb -u root -p powerdns < sql/poweradmin-mysql-update-to-4.0.0.sql`  
  
Updates can also be found from.  
`https://github.com/poweradmin/poweradmin/blob/master/sql/`  
  
### 10.4.18 Restart  mariadb, php and nginx.  
`systemctl restart mariadb`  
`systemctl restart php`  
`systemctl restart nginx`  
### 10.4.19 Open poweradmin.  
`https://<ip DNS1>/poweradmin/`  
You should log in with your user account and see your domain.  
### 10.4.20 Selinux enforcing.  
`vi /etc/crontab`  
`#@reboot root setenforce 0`  
Verify that setroubleshoot is present.  
`rpm -qa| grep setroubleshoot`  
If not present, it will have to be installed.  
`dnf install setroubleshoot`  
### 10.4.21 Restart DNS1.  
`reboot`  
### 10.4.22 Start all services.  
Check in the log if selinux does not block a service.  
```  
systemctl enable --now mariadb  
systemctl enable --now pdns  
systemctl enable --now pdns-recursor  
systemctl enable --now nginx  
systemctl enable --now php-fpm  
 ```  
### 10.4.23 Remove poweradmin_old.  
`rm -rf /var/www/html/poweradmin_old`  
  
### 10.4.24 The End.  
  
