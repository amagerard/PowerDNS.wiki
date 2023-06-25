  
  
[Almalinux](../../TemplateVM/wiki/home)  
### Almalinux/Powerdns  
|[1- Network](./01Network)|2- Pdns|[3- Mariadb](./03Mariadb)|[4- PowerAdmin](./04Poweradmin)| |    
|:---|:---|:---|:---|:---|    
|[5- PdnsRecursor](./05PdnsRecursor)|[6- Selinux](./06Selinux)|[7- GnomeShell](./07GnomeShell)|[8-Synoptic](./08Synoptic)|[09-ManageDns](./09ManageDns)| 
   
|[1- Network](./01Network)|2- Pdns|[3- Mariadb](./03Mariadb)|[4- PowerAdmin](./04Poweradmin)|[5- PdnsRecursor](./05PdnsRecursor)|[6- Selinux](./06Selinux)|      
|:---|:---|:---|:---|:---|:---|      
|[7- GnomeShell](./07GnomeShell)|[8-Synoptic](./08Synoptic)|[09-ManageDns](./09ManageDns)||| 

|[1- Network](./01Network)|[2- Pdns](./02Pdns)|[3- Mariadb](./03Mariadb)|[4- PowerAdmin](./04Poweradmin)|[5- PdnsRecursor](./05PdnsRecursor)|[6- Selinux](./06Selinux)|      
|:---|:---|:---|:---|:---|:---|      
|[7- GnomeShell](./07GnomeShell)|[8-Synoptic](./08Synoptic)|[09-ManageDns](./09ManageDns)||| 

  
# 2. Install pdns.  
It is the version 4.7.4.  
`dnf install pdns pdns-backend-mysql`  
  
## 2.1 Installation.  
In my example:  
Pdns is the dns server that resolves names from the `ol26modk.com` domain .  
  
  
Configure pdns.  
`vi /etc/pdns/pdns.conf`  
```  
local-address=0.0.0.0  
local-port=53  
master=yes  
```  
`systemctl enable --now pdns`  
`systemctl status pdns`  
  
## 2.2 Checking.  
Check that:  
`dnsmasq` and `systemd-resolver` are disabled.  
Service to disable.  
May already be done.  
See the status of this services.  
`systemctl list-unit-files --type=service | grep dnsmasq`    
`systemctl list-unit-files --type=service | grep systemd-resolver`  
To put a service in disable status.  
`systemctl disable <service>`  
  
