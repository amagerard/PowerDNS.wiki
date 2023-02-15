[Almalinux](../../TemplateVM/wiki/home)  
### Almalinux/Powerdns  
|1- Reseau|[2- Pdns](./Pdns)|[3- Mariadb](./Mariadb)|[4- PowerAdmin](./PowerAdmin)|  
|:---|:---|:---|:---|  
|[5- PdnsRecursor](./PdnsRecursor)|[6- Selinux](./Selinux)|[7- GnomeShell](GnomeShell)||  
  
  
# 1. Réseau  
  
## 1.1 Pré-requis  
[TemplateVM  est installé.](../../TemplateVM/wiki/installation)  
## 1.2 Précaution  
Je ne conseille pas d'installer un serveur DNS de test  dans le même Lan  
que votre entreprise. L'administrateur réseau pourrait ne pas apprécier.  
J'isole mon DNS de test avec pfsense ou ipfire.  
## 1.3 Configuration reseau  
Cette procédure est sur la base de cet exemple.  
Ip : 192.168.90.41/24  
Gateway: 192.168.90.254  
Domaine: ol26modk.com  
Nom serveur: dns1.ol26modk.com  
  
`vi /etc/hostname`  
``` 
dns1  
```
Au prompt vous aurez : `<username>@dns1`  
  
Ce fichier est consulté avant l ‘accès à l ‘internet  
`vi /etc/hosts`  
```vim  
127.0.0.1   localhost localhost.localdomain localhost4 localhost4.localdomain4  
192.168.90.41  dns1.ol26modk.com  dns1  
```  
`vi /etc/sysconfig/network`  
```vim  
 # Created by anaconda  
# # Created by anaconda  
 networking=yes  
 HOSTNAME=dns1.ol26modk.com  
```  
`vi /etc/sysconfig/network-scripts/ifcfg-eth0`  
Mettre un «# » devant la ligne pour désactiver le dhcp et  
supprimer les « # » pour l’IP statique.  
```  
# config ethernet card -------  
NAME=eth0  
DEVICE=eth0  
HWADDR="00:0C:29:F7:26:15"  
ONBOOT="yes  
#  
### mode dhcp ------  
#BOOTPROTO="dhcp"  
#  
### mode static -------  
BOOTPROTO="none"  
IPADDR=192.168.90.41  
# prefix CIDR as netmask  
PREFIX=24  
GATEWAY=192.168.90.254  
#  
###  DNS  
DNS1=1.1.1.1  
#DNS2=  
DOMAIN="ol26modk.com"  
```  
Ne pas oublier de modifier l’adresse mac de la carte réseau.   
Réinitialiser la carte reseau.  
`ifconfig eth0 0.0.0.0`  
`systemctl restart NetworkManager`  
`ifconfig`  
  
 
Mise à jour :  
`dnf  update`  
