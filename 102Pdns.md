  
[Home](../../TemplateVM/wiki/home)  
### RedHat10/Powerdns  
|[1- Network](./101Network)|2- Pdns|[3- Mariadb](./103Mariadb)|[4- PowerAdmin](./104Poweradmin)|[5- PdnsRecursor](./105PdnsRecursor)|[6- Selinux](./106Selinux)|  
|:---|:---|:---|:---|:---|:---|  
|[7- GnomeShell](./107GnomeShell)|[8-Synoptic](./108Synoptic)|[09-ManageDns](./109ManageDns)|[10-Troubleshoots](./110Troubleshoots)|[11-Adguardhome](./111Adguardhome)|  
  
  
# 2. Install pdns.  
It is the version 5.0.7-1.  
`dnf install pdns pdns-backend-mysql`  
  
## 2.1 Installation.  
In my example:  
Pdns is the dns server that resolves names from the `ol26modk.com` domain .  
  
  
Configure pdns.  
`vi /etc/pdns/pdns.conf`  
Uncomment the lines and disable ipv6.  
```  
local-address=0.0.0.0  
local-port=53  
```  
`systemctl enable --now pdns`  
`systemctl status pdns`  
  
## 2.2 Checking.  
Check that:  
`dnsmasq` and `systemd-resolved` are disabled.  
Service to disable.  
May already be done.  
See the status of this services.  
`systemctl list-unit-files --type=service | grep dnsmasq`  
`systemctl list-unit-files --type=service | grep systemd-resolved`  
To put a service in disable status.  
`systemctl disable <service>`  
  
