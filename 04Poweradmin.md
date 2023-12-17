  
 [Almalinux](../../TemplateVM/wiki/home)  
### Almalinux/Powerdns  
|[1- Network](./01Network)|[2- Pdns](./02Pdns)|[3- Mariadb](./03Mariadb)|4- PowerAdmin|[5- PdnsRecursor](./05PdnsRecursor)|[6- Selinux](./06Selinux)|      
|:---|:---|:---|:---|:---|:---|      
|[7- GnomeShell](./07GnomeShell)|[8-Synoptic](./08Synoptic)|[09-ManageDns](./09ManageDns)|[10-Update](./10Update)||   
  
# 4. Poweradmin.  
  
## 4.1 Php.  
PHP installation from the remi repository.  
`dnf install http://fr2.rpmfind.net/linux/remi/enterprise/remi-release-9.2.rpm`  
Choose php version 8.3    
PHP module flow reset.  
`dnf module reset php`  
Enable PHP module stream: REMI-8.3.  
`dnf module enable php:remi-8.3`  
Install php packages.  
`dnf install php-common php-pdo php-cli php-fpm php-mbstring php-opcache php-xml php  php-mysqlnd php-gd php-intl`  
Start the php-fpm service.  
`systemctl enable --now   php-fpm`  
`systemctl status  php-fpm`  
  
## 4.2 Nginx.  
`dnf install nginx`  
Delete IPv6  et change root.  
`vi /etc/nginx/nginx.conf` 
```  
  # listen       [::]:80;
  # root         /usr/share/nginx/html;
    root         /var/www/html;
```  
`systemctl enable --now   nginx`  
`systemctl status nginx`  
  
## 4.3 Poweradmin.  
### 4.3.1 Installation.  
Download the latest version of poweradmin from the site.  
https://www.poweradmin.org/  
The version I use is V3-6-1 (OCT 27, 2023).  
`cd /opt`  
`wget https://github.com/poweradmin/poweradmin/archive/refs/tags/v3.6.1.tar.gz`  
`tar xvzf v3.6.1.tar.gz`  
`cp -R /opt/poweradmin-3.6.1 /var/www/html/`  
`mv /var/www/html/poweradmin-3.6.1 /var/www/html/poweradmin`  
`chown -R nginx:nginx /var/www/html/poweradmin`  
### 4.3.2 Configuration.  
Browser: firefox or chromium.  
`http://localhost/poweradmin/install/`  
or `http://<IP>/poweradmin/install/`  
Step1:  
"Je préfère continuer en français."  
You have guessed that i am French.  
I am not very good in English but i learn.  
  
Step2:  
"blah blah"  
  
Step3:  (in french of course )
```  
       utilisateur : adminpdns  
       mot de passe : 641fqAB4d
       Database type: MySQL
       Hostname: localhost
       DB port : 3306
       database : powerdns  
       poweradmin administrator password: D51mAB49!  
```  
Step4:  
```  
       Nom d'utilisateur: teacher  
       Mot de passe : 0YhklGDvF  
       Hostmaster : hostmaster.ol26modk.com  
       Primary server dns1.ol26modk.com  
       Secondary server " "  
 ```  
 Step5:  
Be careful about "CREATE USER 'teacher'@'localhost' IDENTIFIED WITH mysql_native_password BY '0YhklGDvF'; '  
You have an error in your SQL syntax.  
```  
       CREATE USER 'teacher'@'localhost' IDENTIFIED WITH mysql_native_password BY '0YhklGDvF';  
       GRANT SELECT, INSERT, UPDATE, DELETE ON powerdns.* TO 'teacher'@'localhost'; 
      
```  

I put : 
`CREATE USER 'teacher'@'localhost' IDENTIFIED BY '0YhklGDvF'; `  
```  
You have to open MariaDB on line in command.  
mariadb -u root -p 
use powerdns ;  
       CREATE USER 'teacher'@'localhost' IDENTIFIED BY '0YhklGDvF';  
       GRANT SELECT, INSERT, UPDATE, DELETE  ON powerdns.*  TO 'teacher'@'localhost';  
       flush privileges;      
  ```  
  
 Step6:  
```  
  <?php  
$db_host = 'localhost';  
$db_name = 'powerdns';  
$db_user = 'teacher';  
$db_pass = '0YhklGDvF';  
$db_type = 'mysql';  
  
$session_key = '#sDjrhCv(D60yAH8^D)w-qc^SqQy)N_GBQ#yhYYj!(JzA-';  
  
$iface_lang = 'fr_FR';  
  
$dns_hostmaster = 'hostmaster.ol26modk.com';  
$dns_ns1 = 'dns1.ol26modk.com';  
$dns_ns2 = '&amp;quot; &amp;quot;';  
  
$ignore_install_dir = true;  
```  
Be careful: change `$dns_ns2 = ' '`  

You must copy the contents of what is displayed in step 6 and paste it in config.inc.php.   
What is above is an example.  
`vi /var/www/html/poweradmin/inc/config.inc.php`  
`chown nginx:nginx /var/www/html/poweradmin/inc/config.inc.php`  

Step 7:  
You should (must!) remove the directory "install/".   
`mv /var/www/html/poweradmin/install /var/www/html/poweradmin/backup`  
  
  
## 4.3.4 First session.  
`http://localhost/poweradmin/`  
or `http://<IP>/poweradmin/` 
```  
         Nom d'utilisateur : admin  
         Mot de passe      : D51mAB49!  
```  
Go to [ManageDns](./09ManageDns) if you want to add a record.  
 
## 4.3.5  Apache(s).  
### 4.3.5.1 Create certificates.  
I need:  
/etc/ssl/certs/dns1.crt (to be created).  
/etc/ssl/certs/CA.crt  (already exists).  
/etc/ssl/private/dns1.key (to be created).  
Repeat the [TemplateVM/certificate chapter 6.3.1](../../TemplateVM/wiki/06Certificates) procedure to create dns1.key and dns1.crt.  
```  
openssl genrsa  -out /etc/ssl/private/dns1.key 4096  
openssl req -new  -days 365 -key /etc/ssl/private/dns1.key -out /etc/ssl/certs/dns1.csr  
openssl ca -config /etc/ssl/openssl.cnf -out /etc/ssl/certs/dns1.crt -in /etc/ssl/certs/dns1.csr  
chmod 400 /etc/ssl/private/dns1.key  
chmod 400 /etc/ssl/certs/dns1.crt  
rm   /etc/ssl/certs/dns1.csr 
```    
### 4.3.5.2 SSL module for apache.  
`dnf install mod_ssl`  
### 4.3.5.3 Configure apache(s).  
Apache custom reconfiguration.  
  
- Site configuration folder.  
`mkdir /etc/httpd/sites-available`  
- Folder of sites taken into account by apache.  
`mkdir /etc/httpd/sites-enabled`  
- Moved the default ssl.conf file.  
`mv /etc/httpd/conf.d/ssl.conf /etc/httpd/sites-available/ssl_ori.conf`  
```
Be careful after update httpd.    
Update httpd restore `/etc/httpd/conf.d/ssl.conf`.    
`mv /etc/httpd/conf.d/ssl.conf  /etc/httpd/sites-available/ssl_ori.conf`
```  
- Configuring httpd.conf.  
`vi /etc/httpd/conf/httpd.conf`  
```  
#Add the line "Listen 443" after "Listen 80".  
Listen 80  
Listen 443  
# Add at the end of the file.  
Include /etc/httpd/sites-enabled  
```  
### 4.3.5.4 Poweradmin.conf.  
`vi /etc/httpd/sites-available/poweradmin.conf`  
```  
                 ##  Virtualhost listening to port 80  
       <VirtualHost *:80>  
                 ## Server name to which the VHOST must answer  
       ServerName dns1.ol26modk.com  
                 ## redirection to https  
       redirect permanent  /  https://dns1.ol26modk.com/  
       </VirtualHost>  
  
       <VirtualHost *:443>  
                 ## Server name to which the VHOST must answer  
       ServerName dns1.ol26modk.com  
                 ## mail du webmaster  
       ServerAdmin support@ol26modk.com  
                 ## Site file root  
       DocumentRoot /var/www/html/  
                 ## Site launch files  
       DirectoryIndex index.php index.htm index.html  
  
                  # Logs files for Apache  
       CustomLog "/var/log/httpd/poweradmin-access_log" combined  
       ErrorLog  "/var/log/httpd/poweradmin-error_log"  
  
                  # strongest security  
       SSLProtocol all -SSLv2 -SSLv3  
       SSLCipherSuite HIGH:MEDIUM:!aNULL:!MD5:!SEED:!IDEA:!RC4  
       SSLHonorCipherOrder on  
  
                  # files where the certificates are  
                  # /etc/ssl link to /etc/pki/tls/  
       SSLCertificateFile   /etc/ssl/certs/dns1.crt  
       SSLCertificateKeyFile  /etc/ssl/private/dns1.key  
                  #SSLCertificateChainFile  
       SSLCACertificateFile     /etc/ssl/certs/CA.crt  
  
                 ## Definition of rights on the file  
       <Directory /var/www/html/poweradmin>  
                 ## Options chosen  
       Options +FollowSymLinks -Indexes  -ExecCGI  
                 ## The none option does not allow htaccess in a site  
       AllowOverride   all  
                  ## we allow everyone  
                  # Require all granted  
                  ## order for prohibitions, authorizations  
       Order deny,allow  
                 ## total prohibition  
       Deny from all  
                 ## authorizes everything  
       Allow from all  
                 ## Authorizes the Group Apache  
                 #Allow  from group teacher  
                 ## authorizes subnets  
       Require ip  192.168.20.0/29 192.168.80.0/24 192.168.90.0/24  
                 ## Ensure the upper file safety settings  
       Satisfy all  
                 ## Find of rights definitions  
       </Directory>  
                 ##End of the definition of VHOST  
    </VirtualHost>  
  
```  
Create the link of the poweradmin.conf file in the sites-enabled folder.  
`ln -s /etc/httpd/sites-available/poweradmin.conf /etc/httpd/sites-enabled/poweradmin.conf`  
  
`systemctl restart  httpd`  
`systemctl status   httpd`  
  
