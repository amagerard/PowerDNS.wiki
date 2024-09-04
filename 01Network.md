  
  
 [Almalinux](../../TemplateVM/wiki/home)  
### Almalinux/Powerdns  
|1- Network|[2- Pdns](./02Pdns)|[3- Mariadb](./03Mariadb)|[4- PowerAdmin](./04Poweradmin)|[5- PdnsRecursor](./05PdnsRecursor)|[6- Selinux](./06Selinux)|      
|:---|:---|:---|:---|:---|:---|      
|[7- GnomeShell](./07GnomeShell)|[8-Synoptic](./08Synoptic)|[09-ManageDns](./09ManageDns)|[10-Update](./10Update)|| 
   
  
  
# 1. Network.  
  
## 1.1 Prerequisites.  
The VM PowerDns is a TemplateVM clone.  
See the installation of [TemplateVM](../../TemplateVM/wiki/01Installation).  
The status of selinux is 'permissive'.  
`vi /etc/crontab`  
```  
@reboot root setenforce 0  
``` 
Be careful.   
``` 
Update september 4 ,2024.  
This is  the Almalinux version 9.4 , pdns-4.8.4, MariaDB-server-11.5.2 , poweradmin 3.8.1  
It's not apache but nginx  
``` 
If you already have a PowerDns Almalinux 9.1 or 9.2 version, see [Update december 16,2023 with apache](./10Update).  

## 1.2 Precaution.  
I do not recommend installing  VM PowerDns in the same Lan  
as your company. The network administrator might not like it.  
I isolate my VM PowerDns  with pfsense or ipfire.  
## 1.3  Network configuration.  
This procedure is based on this example.  
Dns1 server ip : &nbsp;&nbsp;`192.168.90.41/24`  
Gateway: `192.168.90.254`  
Domain: `ol26modk.com`  
Dns1 Server name: `dns1.ol26modk.com`  
  
`vi /etc/hostname`  
```  
dns1  
```  
At the prompt you will have:`<username>@dns1`.  
  
This file is consulted before access to the internet.  
`vi /etc/hosts`  
```  
127.0.0.1   localhost localhost.localdomain localhost4 localhost4.localdomain4  
192.168.90.41  dns1.ol26modk.com  dns1  
```  
`vi /etc/sysconfig/network`  
```  
 # Created by anaconda  
# # Created by anaconda  
 networking=yes  
 HOSTNAME=dns1.ol26modk.com  
```  
`vi /etc/sysconfig/network-scripts/ifcfg-eth0`  
Put a “#” in front of the line to deactivate the dhcp and  
remove the “#” for the static IP.  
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
Do not forget to change the mac address of the network card.  
Reset the network card.  
`ifconfig eth0 0.0.0.0`  
`systemctl restart NetworkManager`  
`ifconfig`  
  
  
Update.  
`dnf  update`  

## 1.4 Firewall.  
Take over the rules of the TemplateVM firewall.  
See [Firewall configuration](../../TemplateVM/wiki/03Firewall)  
Add rules.  
  ```  
  ufw allow 'DNS'  
  ufw allow 'WWW Full'  
  ```  
 `ufw status verbose`  
```  
 Status: active  
Logging: on (medium)  
Default: deny (incoming), deny (outgoing), disabled (routed)  
New profiles: skip  
  
To                         Action      From  
--                         ------      ----  
22                         ALLOW IN    192.168.14.0/29  
53/udp                     ALLOW IN    Anywhere 
80,443/tcp (WWW Full)      ALLOW IN    Anywhere  
  
123/udp (NTP2)             ALLOW OUT   Anywhere  
25/tcp (SMTP)              ALLOW OUT   Anywhere 
587/tcp (SMTP TLS)         ALLOW OUT   Anywhere  
465/tcp (SMTP SSL)         ALLOW OUT   Anywhere  
143/tcp (IMAP TLS)         ALLOW OUT   Anywhere  
993/tcp (IMAP SSL)         ALLOW OUT   Anywhere  
53 (DNS)                   ALLOW OUT   Anywhere  
80,443/tcp (WWW Full)      ALLOW OUT   Anywhere  
67,68/udp (DHCP)           ALLOW OUT   Anywhere  
```  
Restart Dns1 server.  
`reboot` or `init6`  