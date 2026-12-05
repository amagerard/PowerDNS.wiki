
  
[Home](../../TemplateVM/wiki/home)  
### RedHat10/Powerdns  
|[1- Network](./101Network)|[2- Pdns](./102Pdns)|[3- Mariadb](./103Mariadb)|4- PowerAdmin|[5- PdnsRecursor](./105PdnsRecursor)|[6- Selinux](./106Selinux)|  
|:---|:---|:---|:---|:---|:---|  
|[7- GnomeShell](./107GnomeShell)|[8-Synoptic](./108Synoptic)|[09-ManageDns](./109ManageDns)|[10-Troubleshoots](./110Troubleshoots)|[11-Adguardhome](./111Adguardhome)|  
  
# 4. Poweradmin.  
  
## 4.1 Php.  
PHP installation from the remi repository.  
`dnf install https://rpms.remirepo.net/enterprise/remi-release-10.rpm`  
  
`dnf update`  
  
Choose php version 8.6  
  
PHP module flow reset.  
`dnf module reset php`  
Enable PHP module stream: REMI-8.6.  
`dnf module enable php:remi-8.6`  
Install php packages.  
`dnf install php-common php-pdo php-cli php-fpm php-mbstring php-opcache php-xml php  php-mysqlnd php-gd php-intl`  
  
Start the php-fpm service.  
`systemctl enable --now   php-fpm`  
`systemctl status  php-fpm`  
  
## 4.2 Nginx.  
`dnf install nginx`  
  
Nginx custom reconfiguration.  
  - Site configuration folder.  
`mkdir /etc/nginx/sites-available`  
- Folder of sites taken into account by nginx.  
`mkdir /etc/nginx/sites-enabled`  
- Folder poweradmin logs.  
`mkdir /var/log/nginx/poweradmin`  
  
- Configure nginx.conf.  
  
The documentation can be found.  
`https://github.com/poweradmin/poweradmin/blob/master/nginx.conf.example`  
  
The default folder for nginx is `/usr/share/nginx/html`.  
  
I prefer change to `/var/www/html`  
  
Edit nginx.conf  
Before making a backup of your nginx.conf.  
` cp /etc/nginx/nginx.conf /etc/nginx/nginx.conf_backup`  
Erase nginx.conf.  
` > /etc/nginx/nginx.conf`  
Edit nginx.conf.  
`vi /etc/nginx/nginx.conf`  
```  
# For more information on configuration, see:  
#   * Official English Documentation: http://nginx.org/en/docs/  
#   * Official Russian Documentation: http://nginx.org/ru/docs/  
  
user nginx;  
worker_processes auto;  
error_log /var/log/nginx/error.log notice;  
pid /run/nginx.pid;  
  
# Load dynamic modules. See /usr/share/doc/nginx/README.dynamic.  
include /usr/share/nginx/modules/*.conf;  
  
events {  
    worker_connections 1024;  
}  
  
http {  
    log_format  main  '$remote_addr - $remote_user [$time_local] "$request" '  
                      '$status $body_bytes_sent "$http_referer" '  
                      '"$http_user_agent" "$http_x_forwarded_for"';  
  
    access_log  /var/log/nginx/access.log  main;  
  
    sendfile            on;  
    tcp_nopush          on;  
    keepalive_timeout   65;  
    types_hash_max_size 4096;  
  
    include             /etc/nginx/mime.types;  
    default_type        application/octet-stream;  
  
    # Load modular configuration files from the /etc/nginx/conf.d directory.  
    # See http://nginx.org/en/docs/ngx_core_module.html#include  
    # for more information.  
    include /etc/nginx/conf.d/*.conf;  
    include /etc/nginx/sites-enabled/*;  
}  
```  
Edit poweradmin.conf.  
` vi /etc/nginx/sites-available/poweradmin.conf`  
 ```  
 server {  
       listen 80;  
       server_name dns1.ol26modk.com;  
       root /var/www/html;  
       index index.php index.html;  
  
  ## Poweradmin subfolder location  
    location / {  
        try_files $uri $uri/ /poweradmin/index.php?$args;  
        }  
  
     location ~ \.php$ {  
        try_files $uri =404;  
        fastcgi_split_path_info ^(.+\.php)(/.+)$;  
        fastcgi_pass unix:/var/run/php-fpm/www.sock;  
        fastcgi_index index.php;  
        include fastcgi_params;  
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;  
        fastcgi_param PATH_INFO $fastcgi_path_info;  
  
        # Ensure HTTP Authorization header is forwarded for API authentication  
        fastcgi_param HTTP_AUTHORIZATION $http_authorization;  
        }  
  
       }  
```  
Create the link of the poweradmin.conf in the sites-enabled folder.  
`ln -s /etc/nginx/sites-available/poweradmin.conf /etc/nginx/sites-enabled/poweradmin.conf`  
  
Change apache group by nginx.  
`cd /var/lib/php`  
`chgrp -R nginx opcache`  
`chgrp -R nginx  session`  
`chgrp -R nginx wsdlcache`  
  
Change user and group by nginx.  
`vi /etc/php-fpm.d/www.conf`  
```  
user : nginx  
group : nginx  
```  
Restart php-fpm and nginx services.  
`systemctl restart php-fpm`  
`systemctl enable --now  nginx`  
  
## 4.3 Poweradmin.  
### 4.3.1 Installation.  
Download the latest version of poweradmin from the site.  
`https://github.com/poweradmin/poweradmin`  
The version I use is V4-4-3 (Nov 18, 2026).  
`cd /opt`  
`wget https://github.com/poweradmin/poweradmin/archive/refs/tags/v4.4.3.tar.gz`  
`tar xvzf v4.4.3.tar.gz`  
`cp -R /opt/poweradmin-4.4.3 /var/www/html/`  
`mv /var/www/html/poweradmin-4.4.3 /var/www/html/poweradmin`  
`chown -R nginx:nginx /var/www/html/poweradmin`  
### 4.3.2 Configuration.  
Browser: firefox or chromium.  
`http://localhost/poweradmin/install/`  
or `http://<IP>/poweradmin/install/`  
Step1:  
"Choose a language for installation to  English".  
`Begin Installation`  
  
Step2:  
"System Requirements Check".  
"All required components are available".  
`Continue to step 3`  
  
 Step3:  
"Getting Ready".  
"It's all OK".  
`Continue to step 4`  
  
Step4:  
" Configuring Database Connection".  
```  
       Database type: MySQL  
       Username : adminpdns  
       Password : 641fqAB4d  
       Hostname: localhost  
       DB port : 3306  
       database : powerdns  
       poweradmin administrator password: D51mAB49!  
```  
`Continue to step 5`  
  
Step5:  
" Setup account and name servers".  
  
```  
       Username: teacher  
       Password: 0YhklGDvF  
       Hostmaster : hostmaster.ol26modk.com  
       Primary server: dns1.ol26modk.com  
       Secondary server: dns2.ol26modk.com  
 ```  
`Continue to step 6`  
  
 Step6:  
 "Create limited-rights user".  
 "Choose Database Commands - Specific Host (localhost)".  
  
You have to open MariaDB on line in command.  
```  
mariadb -u root -p  
use powerdns ;  
       CREATE USER 'teacher'@'localhost' IDENTIFIED BY '0YhklGDvF';  
       GRANT SELECT, INSERT, UPDATE, DELETE  ON powerdns.*  TO 'teacher'@'localhost';  
       flush privileges;  
  ```  
 `Continue to step 7`  
  
 Step7:  
 "Create configuration file".  
 ```  
<?php  
  
/**  
 * Poweradmin Settings Configuration File  
 *  
 * Generated by the installer on 2026-11-22 12:32:54  
 */  
  
return [  
    /**  
     * Database Settings  
     */  
    'database' => [  
        'host' => 'localhost',  
        'name' => 'powerdns',  
        'user' => 'teacher',  
        'password' => '0YhklGDvF',  
        'type' => 'mysql',  
    ],  
  
    /**  
     * Security Settings  
     */  
    'security' => [  
        'session_key' => 'UY)m2X!2qwGXw@L8J_r5ZV38dh-sQ%zmL0xy7OuJ0xItva',  
    ],  
  
    /**  
     * Interface Settings  
     */  
    'interface' => [  
        'language' => 'en_EN',  
    ],  
  
    /**  
     * DNS Settings  
     */  
    'dns' => [  
        'hostmaster' => 'hostmaster.ol26modk.com',  
        'ns1' => 'dns1.ol26modk.com',  
        'ns2' => 'dns2.ol26modk.com',  
    ]  
```  
Be careful: change `dns_ns2 = ''`  
  
You must copy the contents of what is displayed in step 7 and paste it in settings.php.  
What is above is an example.  
`vi /var/www/html/poweradmin/config/settings.php`  
```  
<?php  
  
/**  
 * Poweradmin Settings Configuration File  
 *  
 * Generated by the installer on 2025-09-23 18:11:53  
 */  
  
return [  
    /**  
     * Database Settings  
     */  
    'database' => [  
        'host' => 'localhost',  
        'name' => 'powerdns',  
        'user' => 'teacher',  
        'password' => '0YhklGDvF',  
        'type' => 'mysql',  
    ],  
  
    /**  
     * Security Settings  
     */  
    'security' => [  
        'session_key' => 'UY)m2X!2qwGXw@L8J_r5ZV38dh-sQ%zmL0xy7OuJ0xItva',  
    ],  
  - Configuring nginx.conf.  
` mv /etc/nginx/nginx.conf /etc/nginx/nginx.conf_http`  
  
`vi /etc/nginx/nginx.conf`  
    /**  
     * Interface Settings  
     */  
    'interface' => [  
        'language' => 'en_EN',  
    ],  
  
    /**  
     * DNS Settings  
     */  
    'dns' => [  
        'hostmaster' => 'hostmaster.ol26modk.com',  
        'ns1' => 'dns1.ol26modk.com',  
        'ns2' => '',  
    ]  
];  
```  
  
`chown nginx:nginx /var/www/html/poweradmin/config/settings.php`  
  
`Continue to step 8`  
  
Step 8:  
"Installation complete".  
You should (must!) remove the directory "install/".  
`mv /var/www/html/poweradmin/install /var/www/html/poweradmin/backup`  
  
  
## 4.3.4 First session.  
`http://localhost/poweradmin/`  
or `http://<IP>/poweradmin/`  
```  
         Nom d'utilisateur : admin  
         Mot de passe      : D51mAB49!  
```  
Go to [ManageDns](./109ManageDns) if you want to add a record.  
  
## 4.3.5  Nginx ssl.  
### 4.3.5.1 Create certificates.  
I need:  
/etc/ssl/certs/dns1-mldsa.crt (to be created).  
/etc/ssl/certs/CA-mldsa.crt  (already exists).  
/etc/ssl/private/dns-mldsa.key (to be created).  
Repeat the [TemplateVM/certificate chapter 6.3.2](../../TemplateVM/wiki/106Certificates) procedure to create dns1-mldsa.key and dns1-mldsa.crt.  
`cp /etc/pki/tls/openssl.cnf_mldsa /etc/pki/tls/openssl.cnf`  
`openssl genpkey -algorithm mldsa65 -out /etc/ssl/private/dns1-mldsa.key`  
`openssl req -new -days 365 -key /etc/ssl/private/dns1-mldsa.key -out /etc/ssl/certs/dns1-mldsa.csr`  
```  
Country Name (2 letter code) [XX]:FR  
State or Province Name (full name) []:France  
Locality Name (eg, city) [Default City]:Versailles  
Organization Name (eg, company) [Default Company Ltd]:ol26modk  
Organizational Unit Name (eg, section) []:office  
Common Name (eg, your name or your server's hostname) []:dns1.ol26modk.com  
Email Address []:support@ol26modk.com  
```  
`openssl ca -config /etc/ssl/openssl.cnf -out /etc/ssl/certs/dns1-mldsa.crt -in /etc/ssl/certs/dns1-mldsa.csr`  
`chmod 400 /etc/ssl/private/dns1-mldsa.key`  
`chmod 400 /etc/ssl/certs/dns1-mldsa.crt`  
  
### 4.3.5.2 htaccess  module for nginx.  
You will be prompted for authentication to access the web page.  
  
`dnf install httpd-tools`  
May already be installed.  
  
Create login  and password for .htpasswd.  
`mkdir /etc/nginx/htaccess`  
Example :  
login : teacher  
password : 6412AB6F  
`htpasswd -c /etc/nginx/htaccess/.htpasswd teacher`  
### 4.3.5.3 Configure Nginx ssl .  
nginx custom reconfiguration.  
  
- Configuring nginx.conf.  
Before making a backup of your nginx.conf.  
`cp /etc/nginx/nginx.conf /etc/nginx/nginx.conf_http`  
Erase nginx.conf.  
` > /etc/nginx/nginx.conf`  
Edit nginx.conf.  
`vi /etc/nginx/nginx.conf`  
```  
 # For more information on configuration, see:  
#   * Official English Documentation: http://nginx.org/en/docs/  
#   * Official Russian Documentation: http://nginx.org/ru/docs/  
  
user nginx;  
worker_processes auto;  
error_log /var/log/nginx/error.log;  
pid /run/nginx.pid;  
  
# Load dynamic modules. See /usr/share/doc/nginx/README.dynamic.  
include /usr/share/nginx/modules/*.conf;  
  
events {  
    worker_connections 1024;  
}  
  
http {  
    log_format  main  '$remote_addr - $remote_user [$time_local] "$request" '  
                      '$status $body_bytes_sent "$http_referer" '  
                      '"$http_user_agent" "$http_x_forwarded_for"';  
  
    access_log  /var/log/nginx/access.log  main;  
  
    # -- nginx paranoia--  
  
    client_body_buffer_size 1k;  
    client_max_body_size    1m;  
    large_client_header_buffers 2 1k;  
  
  
    # Prevent clickjacking attacks  
    add_header X-Frame-Options "SAMEORIGIN" always;  
  
    # Add an HSTS header to your nginx server  
    add_header Strict-Transport-Security "max-age=31536000; includeSubdomains; always";  
  
    # Cross-site scripting protection  
    add_header X-XSS-Protection "1; mode=block";  
  
    # Prevention of MIME confusion-based attacks  
    add_header X-Content-Type-Options "nosniff" always;  
  
    # Hide X-Powered-By header  
    proxy_hide_header X-Powered-By;  
  
    # Referrer policy  
    add_header Referrer-Policy "origin-when-cross-origin" always;  
  
    #--End  nginx paranoia --  
  
    server_tokens      off;  
    sendfile            on;  
    tcp_nopush          on;  
    tcp_nodelay         on;  
    keepalive_timeout   65;  
    types_hash_max_size 4096;  
  
    include             /etc/nginx/mime.types;  
    default_type        application/octet-stream;  
  
    # Load modular configuration files from the /etc/nginx/conf.d directory.  
    # See http://nginx.org/en/docs/ngx_core_module.html#include  
    # for more information.  
    include /etc/nginx/conf.d/*.conf;  
    include /etc/nginx/sites-enabled/*;  
    ;  
```  
- Configuring poweradmin.conf.  
Before making a backup of your poweradmin.conf.  
` cp /etc/nginx/sites-available/poweradmin.conf /etc/nginx/sites-available/poweradmin_http.conf`  
Erase poweradmin.conf.  
`> /etc/nginx/sites-available/poweradmin.conf`  
  
Be careful,only the subnets `127.0.0.1  , 192.168.90.41/32 and 192.168.80.0/24` are allowed.  
Edit poweradmin.conf.  
`vi /etc/nginx/sites-available/poweradmin.conf`  
```  
server {  
#Listen 80  
         listen       80;  
  
         server_name  dns1.ol26modk.com;  
  
# redirect to https  
         return 301 https://$host$request_uri;  
        }  
# Settings for a TLS enabled server.  
#  
server {  
         listen       443 ssl;  
         http2 on;  
  
         server_name  dns1.ol26modk.com;  
         root        /var/www/html;  
  
  
         access_log /var/log/nginx/poweradmin/access.log;  
         error_log  /var/log/nginx/poweradmin/error.log;  
  
         index  index.php index.html;  
  
         ssl_certificate "/etc/ssl/certs/dns1-mldsa.crt";  
         ssl_certificate_key "/etc/ssl/private/dns1-mldsa.key";  
         ssl_protocols     TLSv1.3;  
         ssl_session_cache shared:SSL:1m;  
         ssl_session_timeout  10m;  
         ssl_prefer_server_ciphers off;  
  
# OPENSSL PQC ALGORITHM DIRECTIVES  
         ssl_conf_command  Groups X25519MLKEM768;  
  
# Force ML-DSA as the signature algorithm for certificates  
         ssl_conf_command SignatureAlgorithms ML-DSA-65;  
  
# Load configuration files for the default server block.  
         include /etc/nginx/default.d/*.conf;  
  
  
# Be careful,only the subnets below are allowed.  
# restrictions access  poweradmin  
  
         location /  {  
         try_files $uri $uri/ /poweradmin/index.php?$args;  
         auth_basic "Go out";  
         auth_basic_user_file /etc/nginx/htaccess/.htpasswd;  
         index index.html index htm index.php;  
         autoindex off;  
  
  
#  Connecting NGINX to PHP FPM  
         location ~ \.php$ {  
         try_files $uri = 404;  
         fastcgi_pass unix:/var/run/php-fpm/www.sock;  
         fastcgi_index index.php;  
         fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;  
         include /etc/nginx/fastcgi_params;  
         }  
         allow 127.0.0.1;  
         allow 192.168.90.41/32;  
         allow 192.168.80.0/24;  
         deny all;  
         }  
  
# Block wget user agent  
         if ($http_user_agent ~* (wget|curl) ) {  
         return 403;  
         }  
  
# # block access to files starting with.  
  
         if ($request_uri ~* "\.\.") {  
         return 403;  
         }  
  
         location ~ /\. {  
         deny all; access_log off;  
         log_not_found off;  
         }  
  
         error_page 404 /404.html;  
         location = /40x.html {  
         }  
#  
         error_page 500 502 503 504 /50x.html;  
         location = /50x.html {  
         }  
   }  
```  

`systemctl restart  nginx`  
`systemctl status   nginx`  
  
Temporarily add the following to the client machine's hosts file:  
`192.168.90.41  dns1.ol26modk.com`  
  
Start a session using a browser with the Blink rendering engine and V8 JavaScript engine.  
Example : Chromium , Brave ....  
  
  
  
  
  
  
  
