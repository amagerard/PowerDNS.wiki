[Almalinux](../../TemplateVM/wiki/home)  
### Almalinux/Powerdns  
|[1- Reseau](Reseau)|2- Pdns|[3- Mariadb](./Mariadb)|[4- PowerAdmin](./PowerAdmin)|  
|:---|:---|:---|:---|  
|[5- PdnsRecursor](./PdnsRecursor)|[6- Selinux](./Selinux)|[7- GnomeShell](GnomeShell)||  
# 2. Installer pdns  
`dnf install pdns pdns-backend-mysql`  
  
## 2.1 Installation  
Dans mon exemple:  
Pdns est le serveur dns qui resoud les noms du domaine ol26modk.com.  
  
  
Configurer pdns  
`vi /etc/pdns/pdns.conf`  
```vim  
local-address=0.0.0.0  
local-port=53  
master=yes  
cache-ttl=300  
query-cache-ttl=300  
```  
`systemctl enable --now pdns`  
`systemctl status pdns`  
  
## 2.2 Vérification  
Vérifier que :  
`dnsmasq` et `systemd-resolver` sont disables.  
Service à mettre en disable. Peut être déjà fait.  
Voir le status des tous les services.  
`systemctl list-unit-files --type=service`  
Pour mettre un service en statut disable.  
`systemctl disable <service>`  

