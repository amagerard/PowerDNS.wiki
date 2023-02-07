[Almalinux](/TemplateVM/wiki/home)  
### Almalinux/Powerdns  
|[1- Reseau](/PowerDNS/wiki/reseau)|[2- Pdns](/PowerDNS/wiki/pdns)|[3- Mariadb](/PowerDNS/wiki/mariadb)|4- PowerAdmin|  
|:---|:---|:---|:---|  
|[5- PdnsRecursor](/PowerDNS/wiki/pdns-recursor)|[6- Selinux](/PowerDNS/wiki/selinux)|[7- GnomeShell](/PowerDNS/wiki/gnome-shell)||  
  
# 4. Poweradmin  
  
## 4.1 Php.  
Php fournit par Almalinux est suffisante.  
Je n'ai pas besoin du dépot de Remi.  
https://rpms.remirepo.net/enterprise/9/safe/x86_64/repoview/  
Installation des paquets php.  
`dnf install php-common php-pdo php-cli php-fpm php-mbstring php-opcache php-xml php  php-mysqlnd php-gd php-intl`  
Démarrage du service php-fpm  
`systemctl enable --now   php-fpm`  
`systemctl status  php-fpm`  
  
## 4.2 Apache.  
`dnf install httpd`  
`systemctl enable --now   httpd`  
`systemctl status httpd`  
  
## 4.3 Poweradmin.  
### 4.3.1 Installation.  
Télécharger la dernière version de poweradmin sur le site :  
https://www.poweradmin.org/  
La version que j 'utilise est la V3-4-2 (30 decembre 2022).  
`cd /opt`  
`wget https://github.com/poweradmin/poweradmin/archive/refs/tags/v3.4.2.tar.gz`  
`tar xvzf v3.4.2.tar.gz`  
`cp -R /opt/poweradmin-3.4.2 /var/www/html/`  
`mv /var/www/html/poweradmin-3.4.2 /var/www/html/poweradmin`  
`chown -R apache:apache /var/www/html/poweradmin`  
### 4.3.2 Configuration.  
Navigateur: firefox ou chromium.  
`http://localhost/poweradmin/install/`  
Step1:  
"Je parle Français"  
  
Step2:  
"bla bla"  
  
Step3:  
```  
       utilisateur : adminpdns  
       mot de passe : D51mbtft!  
       database : powerdns  
       power admin administrator : D51mbt49!  
```  
Step4:  
```  
       Nom d'utilisateur: teacher  
       Mot de passe : 0YhklGDvF  
       Hostmaster : hostmaster@ol26modk.com  
       Primary server dns1.ol26modk.com  
 ```  
  
Step5:  
```  
       msql -u root -p  
       use powerdns ;  
       CREATE USER 'teacher'@'localhost' IDENTIFIED BY '0YhklGDvF';  
       GRANT SELECT, INSERT, UPDATE, DELETE  ON powerdns.*  TO 'teacher'@'localhost';  
       flush privileges;  
  ```  
  
 Step6:  
 `vi /var/www/html/poweradmin/inc/config.inc.php`  
```vim  
  <?php  
$db_host = 'localhost';  
$db_name = 'powerdns';  
$db_user = 'teacher';  
$db_pass = '0YhklGDvF';  
$db_type = 'mysql';  
  
$session_key = '#sDjrhCv(D60yAH8^D)w-qc^SqQy)N_GBQ#yhYYj!(JzA-';  
  
$iface_lang = 'fr_FR';  
  
$dns_hostmaster = 'hostmaster@ol26modk.com';  
$dns_ns1 = 'dns1.ol26modk.com';  
$dns_ns2 = '';  
  
$ignore_install_dir = true;  
```  
`chown apache:apache /var/www/html/poweradmin/inc/config.inc.php`  
  
Step 7:  
`mv /var/www/html/poweradmin/install /var/www/html/poweradmin/sauvegarde`  
  
  
## 4.3.4 Accès http.  
`http://localhost/poweradmin/`  
```  
         Nom d'utilisateur : admin  
         Mot de passe      : D51mbt49!  
```  
## 4.3.5 Accès https.  
### 4.3.5.1 Créer les certificats.  
J'ai besoin de :  
/etc/ssl/certs/dns1.crt (à créer).  
/etc/ssl/certs/CA.crt  (existe déjà).  
/etc/ssl/private/dns1.key (à créer).  
Suivre la procédure [Certificats](/TemplateVM/wiki/Certificats)  
Chapitre 6.3.1  
### 4.3.5.2 Module ssl pour apache.  
`dnf install mod_ssl`  
### 4.3.5.3 Configuration http  
Reconfiguration personalisée de httpd.  
  
- Dossier de configuration des sites.  
`mkdir /etc/httpd/sites-available`  
- Dossier des sites pris en compte par httpd.  
`mkdir /etc/httpd/sites-enable`  
- Déplacement du fichier par defaut ssl.conf.  
`mv /etc/httpd/conf.d/ssl.conf /etc/httpd/sites-available`  
- Configuration de httpd.conf.  
`vi /etc/httpd/conf/httpd.conf`  
```vim  
#Ajouter après "Listen 80" la ligne.  
listen 443  
# Ajouter à la fin du fichier.  
Include /etc/httpd/sites-enable  
```  
### 4.3.5.4 Poweradmin.conf.  
`vi /etc/httpd/sites-available/poweradmin.conf`  
```  
##  Virtualhost écoutant sur le port 80  
    <VirtualHost *:80>  
        ## Nom du serveur auquel le vhost doit repondre  
        ServerName dns1.ol26modk.com  
        ## redirection vers https  
        redirect permanent  /  https://dns1.ol26modk.com/  
    </VirtualHost>  
  
    <VirtualHost *:443>  
        ## Nom du serveur auquel le vhost doit repondre  
        ServerName dns1.ol26modk.com  
        ## mail du webmaster  
        ServerAdmin support@ol26modk.com  
        ## racine de fichiers des sites  
        DocumentRoot /var/www/html/  
        ## fichiers lancement du site  
        DirectoryIndex index.php index.htm index.html  
  
        # les fichiers logs pour apache  
        CustomLog "/var/log/httpd/poweradmin-access_log" combined  
        ErrorLog  "/var/log/httpd/poweradmin-error_log"  
  
        # securité la plus forte  
        SSLProtocol all -SSLv2 -SSLv3  
        SSLCipherSuite HIGH:MEDIUM:!aNULL:!MD5:!SEED:!IDEA:!RC4  
        SSLHonorCipherOrder on  
  
        # dossiers ou se trouvent  vos certificats  
        # /etc/ssl liens vers /etc/pki/tls/  
        SSLCertificateFile   /etc/ssl/certs/DNS1.crt  
        SSLCertificateKeyFile  /etc/ssl/private/DNS1.key  
        #SSLCertificateChainFile  
        SSLCACertificateFile     /etc/ssl/certs/CA.crt  
  
         ## définition des droits sur le dossier  
        <Directory /var/www/html/poweradmin>  
         ## options choisies  
         Options +FollowSymLinks -Indexes  -ExecCGI  
         ## l'option none ne  permet pas  le htaccess dans un site  
         AllowOverride   all  
         ## on autorise tout le monde  
         # Require all granted  
         ## ordre pour les interdictions, autorisations  
        Order deny,allow  
         ## interdiction totale  
         Deny from all  
         ## autorise tout  
         Allow from all  
         ## autorise le group apache  
         #Allow  from group teacher  
         ## autorise les subnets  
         Require ip  192.168.20.0/29 192.168.80.0/24 192.168.90.0/24  
         ## assurez le paramètre de sécurité supérieur des fichiers  
         Satisfy all  
         ## Find de la définitions des droits  
        </Directory>  
    ## Fin de la définition du vhost  
    </VirtualHost>  
  
```  
Création du lien du fichier poweradmin.conf dans le dossier sites-enable.  
`ln -s /etc/httpd/sites-available/poweradmin.conf /etc/httpd/sites-enable/poweradmin.conf`  
  
`systemctl restart  httpd`  
`systemctl status   httpd`  
  
## 4.4 Pdns-recursor.  
### 4.4.1 Principe.  
Pdns ne permet pas de faire la redirection pour les autres domaines.  
J 'utilise pdns-recursor pour faire la redirection.  
Fonctionnement:  
Pdns-recursor répond à toutes les demandes dns sur le port 53.  
Si ces demandes concerne le domaine ol26modk.com, pdns-recursor  redirige ces demandes sur le port 8669 à destination de pdns.  
Pour les autres domaines pdns-recursor redirige ces demandes vers un autres serveurs DNS.  
### 4.4.2 Installation.  
`dnf install pdns-recursor`  
`systemctl enable --now pdns-recursor`  
### 4.4.3 Pdns.  
Configuration pdns pour ecouter sur le port 8669  
`vi /etc/pdns/pdns.conf`  
```  
# local-address Local IP addresses to which we bind  
local-address=0.0.0.0  
# local-port    The port on which we listen  
local-port=8669  
```  
