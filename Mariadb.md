  
[Almalinux](/TemplateVM/wiki/home)  
### Almalinux/Powerdns  
|[1- Reseau](/PowerDNS/wiki/reseau)|[2- Pdns](/PowerDNS/wiki/pdns)|3- Mariadb|[4- PowerAdmin](/PowerDNS/wiki/poweradmin)|  
|:---|:---|:---|:---|  
|[5- PdnsRecursor](/PowerDNS/wiki/pdns-recursor)|[6- Selinux](/PowerDNS/wiki/selinux)|[7- GnomeShell](/PowerDNS/wiki/gnome-shell)||  
  
# 3. Installation MariaDB  
## 3.1 Installation.  
  
Mise à jour mariadb en ajout dans les dépôts.  
`curl -LsS https://r.mariadb.com/downloads/mariadb_repo_setup |  bash`  
`dnf update`  
`dnf install MariaDB-server`  
`systemctl enable --now mariadb`  
Securiser MariaDB.  
Exemple pour  mot de passe root: `XTG56qt50!`  
`mariadb-secure-installation`  
```  
Would you like to setup VALIDATE PASSWORD component?  
other key for No  
Please set the password for root here.  
New password:XTG56qt50!            
Remove anonymous users? [Y/n] y  
Disallow root login remotely? [Y/n] y  
Remove test database and access to it? [Y/n] y  
Reload privilege tables now? [Y/n] y  
 ... Success!  
```  
  
## 3.2 Creation de la base powerdns.  
Exemple : création de la base powerdns  et de adminpdns@locahost password: 641fqdb4d.  
`mysql -u root -e "create database powerdns  default character set utf8mb4 collate utf8mb4_bin";`  
  
`mysql -u root -e "CREATE USER 'adminpdns'@'localhost' IDENTIFIED BY '641fqdb4d'";`  
  
`mysql -u root -e "grant all privileges on *.* to adminpdns@localhost";`  
  
`mysql -u root -e "flush privileges";`  
  
## 3.4 remplir la base powerdns.  
Attention, veuillez prendre les  tables sur le site :  
https://doc.powerdns.com/md/authoritative/howtos/  
Celle ci-dessous date du 6 fevrier 2023.  
Faire un copier coller et souhaitons pas d'erreur  car pour recommencer il faudra  
supprimer les tables de powerdns.  
  
Example: configuring mariadb  
Connect to mariadb as a user with sufficient privileges and issue the following commands:  
`mysql -u root -p`  
`use powerdns ;`  
```  
CREATE TABLE domains (  
  id                    INT AUTO_INCREMENT,  
  name                  VARCHAR(255) NOT NULL,  
  master                VARCHAR(128) DEFAULT NULL,  
  last_check            INT DEFAULT NULL,  
  type                  VARCHAR(6) NOT NULL,  
  notified_serial       INT DEFAULT NULL,  
  account               VARCHAR(40) DEFAULT NULL,  
  PRIMARY KEY (id)  
) Engine=InnoDB;  
  
CREATE UNIQUE INDEX name_index ON domains(name);  
  
  
CREATE TABLE records (  
  id                    BIGINT AUTO_INCREMENT,  
  domain_id             INT DEFAULT NULL,  
  name                  VARCHAR(255) DEFAULT NULL,  
  type                  VARCHAR(10) DEFAULT NULL,  
  content               VARCHAR(64000) DEFAULT NULL,  
  ttl                   INT DEFAULT NULL,  
  prio                  INT DEFAULT NULL,  
  change_date           INT DEFAULT NULL,  
  disabled              TINYINT(1) DEFAULT 0,  
  ordername             VARCHAR(255) BINARY DEFAULT NULL,  
  auth                  TINYINT(1) DEFAULT 1,  
  PRIMARY KEY (id)  
) Engine=InnoDB;  
  
CREATE INDEX nametype_index ON records(name,type);  
CREATE INDEX domain_id ON records(domain_id);  
CREATE INDEX recordorder ON records (domain_id, ordername);  
  
  
CREATE TABLE supermasters (  
  ip                    VARCHAR(64) NOT NULL,  
  nameserver            VARCHAR(255) NOT NULL,  
  account               VARCHAR(40) NOT NULL,  
  PRIMARY KEY (ip, nameserver)  
) Engine=InnoDB;  
  
  
CREATE TABLE comments (  
  id                    INT AUTO_INCREMENT,  
  domain_id             INT NOT NULL,  
  name                  VARCHAR(255) NOT NULL,  
  type                  VARCHAR(10) NOT NULL,  
  modified_at           INT NOT NULL,  
  account               VARCHAR(40) NOT NULL,  
  comment               VARCHAR(64000) NOT NULL,  
  PRIMARY KEY (id)  
) Engine=InnoDB;  
  
CREATE INDEX comments_domain_id_idx ON comments (domain_id);  
CREATE INDEX comments_name_type_idx ON comments (name, type);  
CREATE INDEX comments_order_idx ON comments (domain_id, modified_at);  
  
  
CREATE TABLE domainmetadata (  
  id                    INT AUTO_INCREMENT,  
  domain_id             INT NOT NULL,  
  kind                  VARCHAR(32),  
  content               TEXT,  
  PRIMARY KEY (id)  
) Engine=InnoDB;  
  
CREATE INDEX domainmetadata_idx ON domainmetadata (domain_id, kind);  
  
  
CREATE TABLE cryptokeys (  
  id                    INT AUTO_INCREMENT,  
  domain_id             INT NOT NULL,  
  flags                 INT NOT NULL,  
  active                BOOL,  
  content               TEXT,  
  PRIMARY KEY(id)  
) Engine=InnoDB;  
  
CREATE INDEX domainidindex ON cryptokeys(domain_id);  
  
  
CREATE TABLE tsigkeys (  
  id                    INT AUTO_INCREMENT,  
  name                  VARCHAR(255),  
  algorithm             VARCHAR(50),  
  secret                VARCHAR(255),  
  PRIMARY KEY (id)  
) Engine=InnoDB;  
  
CREATE UNIQUE INDEX namealgoindex ON tsigkeys(name, algorithm);  
```  
Pour afficher toutes les tables.  
```  
mysql> show tables;  
+--------------------+  
| Tables_in_powerdns |  
+--------------------+  
| comments           |  
| cryptokeys         |  
| domainmetadata     |  
| domains            |  
| records            |  
| supermasters       |  
| tsigkeys           |  
+--------------------+  
7 rows in set (0.00 sec  
```  
## Connecter pdns à la base powerdns.  
`vi /etc/pdns/pdns.conf`  
Ajouter à la fin du fichier.  
```  
launch=gmysql  
#gmysql parameters    
gmysql-host=127.0.0.1  
gmysql-port=3306  
gmysql-dbname=powerdns  
gmysql-user=adminpdns  
gmysql-password=641fqdb4d  
```  
Nous avons maintenant une base de données et une table vide.  
PowerDNS devrait désormais être en mesure de se lancer en mode monitor et  
d'afficher aucune erreur.  
  
Arret du service pdns.  
`systemctl stop pdns`  
Démarrage en mode monitor.  
`/usr/sbin/pdns_server --daemon=no --guardian=no --loglevel=9`  
```  
gmysql Connection successful. Connected to database 'powerdns' on '127.0.0.1'  
```  
Demarrage "normal" pdns  
`systemctl start  pdns`  
  
## 3.5 Sauvegarde MariadB  
Sauvegarder la base powerdns.  
`mysqldump -u root  -p powerdns   > backup_powerdns.sql`  
Restaurer la base  powerdns.  
`mysql -u root -p powerdns < backup_powerdns.sql`  
