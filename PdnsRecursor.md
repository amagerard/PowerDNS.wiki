[Almalinux](/TemplateVM/wiki/home)  
### Almalinux/Powerdns  
|[1- Reseau](/PowerDNS/wiki/reseau)|[2- Pdns](/PowerDNS/wiki/pdns)|[3- Mariadb](/PowerDNS/wiki/mariadb)|[4- PowerAdmin](/PowerDNS/wiki/poweradmin)|  
|:---|:---|:---|:---|  
|5- PdnsRecursor|[6- Selinux](/PowerDNS/wiki/selinux)|[7- GnomeShell](/PowerDNS/wiki/gnome-shell)||  
  
## 5. Pdns-recursor.  
### 5.1 Principe.  
Pdns ne permet pas de faire la redirection pour les autres domaines.  
J 'utilise pdns-recursor pour faire la redirection.  
Fonctionnement:  
Pdns-recursor répond à toutes les demandes dns sur le port 53.  
Si ces demandes concerne le domaine ol26modk.com, pdns-recursor  redirige ces demandes sur le port 8669 à destination de pdns.  
Pour les autres domaines pdns-recursor redirige ces demandes vers un autres serveurs DNS.  
### 5.2 Installation.  
`dnf install pdns-recursor`  
`systemctl enable --now pdns-recursor`  
### 5.3 Pdns.  
configuration pdns pour ecouter sur le port 8669  
`vi /etc/pdns/pdns.conf`  
```  
# local-address Local IP addresses to which we bind  
local-address=0.0.0.0  
# local-port    The port on which we listen  
local-port=8669  
```  
### 5.4 Pdns-recursor.  
  
`vi /etc/pdns-recursor/recursor.conf`  
Veuillez ajouter  toutes les zones de resolution inverse que vous avez déclarées.  
```  
# forward-zones Zones for which we forward queries, comma separated domain=ip pairs  
forward-zones=ol26modk.com=127.0.0.1:8669, 50.168.192.in-addr.arpa=127.0.0.1:8669, 90.168.192.in-addr.arpa=127.0.0.1:8669  
```  
Mettre le serveur dns de redirection (ici 1.1.1.1).  
```  
# forward-zones-recurse Zones for which we forward queries with recursion bit, comma  
forward-zones-recurse=.=1.1.1.1  
```  
Mettre l' IP du serveur DNS.  
```  
# local-address IP addresses to listen on, separated by spaces or commas.#  
local-address=192.168.90.41  
```  
Port d'écoute de pdns-recursor 53.  
```  
# local-port   port to listen on  
local-port=53  
```  
`systemctl restart pdns-recursor`  
  
### 5.5 Réseau.  
Mettre l'ip de votre serveur DNS.  
`vi /etc/sysconfig/network-scripts/ifcfg-eth0`  
```  
###  DNS ###  
DNS1=192.168.90.41  
#DNS2=8.8.8.8  
```  
`systemctl restart NetworkManager`  
`cat /etc/resolv.conf`  
```vim  
search ol26modk.com  
nameserver 192.168.90.41  
```  
### 5.6 Pare-feu  
  
Créer une règle bidirectionnelle.  
`ufw allow  53/udp`  
`ufw allow OUT 53/udp`  
`ufw status verbose`  
 [Information ufw](/TemplateVM/wiki/pare-feu)  
  
  
Test:  
`nslookup dns1`  
`nslookup dns1.ol26modk.com`  
`nslookup google.fr`  
