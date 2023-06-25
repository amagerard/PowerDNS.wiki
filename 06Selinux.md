
[Almalinux](../../TemplateVM/wiki/home)  
### Almalinux/Powerdns  
|[1- Network](./01Network)|[2- Pdns](./02Pdns)|[3- Mariadb](./03Mariadb)|[4- PowerAdmin](./04Poweradmin)| |    
|:---|:---|:---|:---|:---|    
|[5- PdnsRecursor](./05PdnsRecursor)|6- Selinux|[7- GnomeShell](./07GnomeShell)|[8-Synoptic](./08Synoptic)|[09-ManageDns](./09ManageDns)|    

|[1- Network](./01Network)|[2- Pdns](./02Pdns)|[3- Mariadb](./03Mariadb)|[4- PowerAdmin](./04Poweradmin)|[5- PdnsRecursor](./05PdnsRecursor)|[6- Selinux](./06Selinux)|      
|:---|:---|:---|:---|:---|:---|      
|[7- GnomeShell](./07GnomeShell)|[8-Synoptic](./08Synoptic)|[09-ManageDns](./09ManageDns)||| 
  
# 6. Selinux.  
  
See  [TemplateVM-selinux](../../TemplateVM/wiki/04Selinux).  
  
## 6.1 Selinux Enforcing.  
`vi /etc/crontab`  
```  
#@reboot root setenforce 0  
```  
Stop services on startup.  
`systemctl disable httpd`  
`systemctl disable mariadb`  
`systemctl disable php-fpm`  
`systemctl disable pdns`  
`systemctl disable pdns-recursor`  
Check that setroubleshoot is present.  
`rpm -qa| grep setroubleshoot`  
If not present, it will have to be installed.  
`dnf install setroubleshoot`  
  
Restart the machine.  
`reboot` or `init 6`  
  
## 6.2 Troubleshooting alerts.  
  
Open a console as root.  
`journalctl -f`  
  
Open another console as root.  
  
1- Start each service one by one and view what is displayed `journalctl -f`.  
The log shows selinux errors and offers solution(s).  
`systemctl enable --now <service>`  
`systemctl status <service>`  
Restart the service as many times until you no longer have selinux alert messages.  
  
2- Go to the wikijs web interface to open a session.  
View the log which will show selinux errors and offer you a solution.  
  
  
After fixing all selinux alerts.  
Check services.  
  
`systemctl enable --now mariadb`  
`systemctl status mariadb`  
`systemctl enable --now  httpd`  
`systemctl status httpd` 
`systemctl enable --now php-fpm`  
`systemctl status php-fpm`   
`systemctl enable --now  pdns`  
`systemctl status pdns`  
`systemctl enable --now  pdns-recursor`  
`systemctl status pdns-recursor`  
  
Finally, restart the server.  
`reboot` ou `init 6`  
