  
 [Almalinux](../../TemplateVM/wiki/home)  
### Almalinux/Powerdns  
|[1- Network](./01Network)|[2- Pdns](./02Pdns)|[3- Mariadb](./03Mariadb)|[4- PowerAdmin](./04Poweradmin)| |    
|:---|:---|:---|:---|:---|    
|5- PdnsRecursor|[6- Selinux](./06Selinux)|[7- GnomeShell](./07GnomeShell)|[8-Synoptic](./08Synoptic)|[09-ManageDns](./09ManageDns)|    
  
 |[1- Network](./01Network)|[2- Pdns](./02Pdns)|[3- Mariadb](./03Mariadb)|[4- PowerAdmin](./04Poweradmin)|[5- PdnsRecursor](./05PdnsRecursor)|[6- Selinux](./06Selinux)|      
|:---|:---|:---|:---|:---|:---|      
|[7- GnomeShell](./07GnomeShell)|[8-Synoptic](./08Synoptic)|[09-ManageDns](./09ManageDns)|||  


## 5. Pdns-recursor.  
### 5.1  Principle.  
Pdns does not allow redirection for other domains.  
I am using pdns-recursor to do the redirect.  
Operation:  
Pdns-recursor responds to all dns requests on port 53.  
If these requests concern the `ol26modk.com` domain , pdns-recursor redirects these requests on port 8669 to pdns.  
For other domains pdns-recursor redirects these requests to another dns server.  
### 5.2 Installation.  
`dnf install pdns-recursor`  
`systemctl enable --now pdns-recursor`  
### 5.3 Pdns.  
pdns configuration to listen on port 8669.  
`vi /etc/pdns/pdns.conf`  
```  
# local-address Local IP addresses to which we bind  
local-address=0.0.0.0  
# local-port    The port on which we listen  
local-port=8669  
```  
`systemctl restart pdns`  

### 5.4 Pdns-recursor.  
  
`vi /etc/pdns-recursor/recursor.conf`  
Please put the redirects of areas managed by their servers.  
```  
# forward-zones Zones for which we forward queries, comma separated domain=ip pairs  
forward-zones=ol26modk.com=127.0.0.1:8669, 50.168.192.in-addr.arpa=127.0.0.1:8669, 90.168.192.in-addr.arpa=127.0.0.1:8669  
## If you have AD domain server.    
forward-zones += ol26modk.local=192.168.40.41:53 
```  
Put the redirection dns server (here 1.1.1.1).  
```  
# forward-zones-recurse Zones for which we forward queries with recursion bit, comma  
forward-zones-recurse=.=1.1.1.1  
```  
Put the IP of the DNS server.  
```  
# local-address IP addresses to listen on, separated by spaces or commas.#  
local-address=192.168.90.41  
```  
Pdns-recursor listening port 53.  
```  
# local-port   port to listen on  
local-port=53  
```  
`systemctl restart pdns-recursor`  
  
### 5.5 Network.  
Put the ip of your DNS server.  
`vi /etc/sysconfig/network-scripts/ifcfg-eth0`  
```  
###  DNS ###  
DNS1=192.168.90.41  
#DNS2=8.8.8.8  
```  
`systemctl restart NetworkManager`  
`cat /etc/resolv.conf`  
```  
search ol26modk.com  
nameserver 192.168.90.41  
```  
### 5.6 Firewall.  
  
Create a bi-directional rule.  
Maybe already done.  
`ufw allow  53/udp`  
`ufw allow OUT 53/udp`  
`ufw status verbose`  
 See [Information ufw](../../TemplateVM/wiki/03Firewall)  
  
  
Test:  
`nslookup dns1`  
`nslookup dns1.ol26modk.com`  
`nslookup google.fr`  
