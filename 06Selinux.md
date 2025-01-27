[amagerard/Home](../../TemplateVM/wiki/home)  
### RedHat/Powerdns  
|[1- Network](./01Network)|[2- Pdns](./02Pdns)|[3- Mariadb](./03Mariadb)|[4- PowerAdmin](./04Poweradmin)|[5- PdnsRecursor](./05PdnsRecursor)|6- Selinux|  
|:---|:---|:---|:---|:---|:---|  
|[7- GnomeShell](./07GnomeShell)|[8-Synoptic](./08Synoptic)|[09-ManageDns](./09ManageDns)|[10-Update](./10Update)||  
  
# 6. Selinux.  
  
See  [TemplateVM-selinux](../../TemplateVM/wiki/04Selinux).  
  
## 6.1 Selinux Enforcing.  
Check that setroubleshoot is present.  
`rpm -qa| grep setroubleshoot`  
If not present, it will have to be installed.  
`dnf install setroubleshoot setools-console`  
  
Enable selinux enforcing.  
`setenforce 1`  
  
Stop services.  
`systemctl stop nginx`  
`systemctl stop mariadb`  
`systemctl stop php-fpm`  
`systemctl stop pdns`  
`systemctl stop pdns-recursor`  
  
 ## 6.2 Troubleshooting alerts.  
  
Open a console as root.  
`journalctl -f`  
  
Open another console as root.  
  
#### 6.2.1 Start each service one by one and view what is displayed `journalctl -f`.  
The log shows selinux errors and offers solution(s).  
`systemctl start  <service>`  
`systemctl status <service>`  
  
Example:  
```  
When you should report this as a bug.  
   You can generate a local policy module to allow this access.  
   Do  
   allow this access for now by executing:  
   # ausearch -c 'php-fpm' --raw | audit2allow -M my-phpfpm  
   # semodule -X 300 -i my-phpfpm.pp  
```  
You must do.  
```  
ausearch -c 'php-fpm' --raw | audit2allow -M my-phpfpm  
```  
The answer will be.  
```   
******************** IMPORTANT ***********************  
To make this policy package active, execute:  
  
semodule -i my-phpfpm.pp  
```  
Type the answer.  
`semodule -i my-phpfpm.pp`  
  
Restart the service as many times until you no longer have selinux alert messages.  
  
After fixing all selinux alerts.  
Check services.  
  
`systemctl start  mariadb`  
`systemctl status mariadb`  
`systemctl start  nginx`  
`systemctl status nginx`  
`systemctl start  php-fpm`  
`systemctl status php-fpm`  
`systemctl start  pdns`  
`systemctl status pdns`  
`systemctl start  pdns-recursor`  
`systemctl status pdns-recursor`  
  
#### 6.2.2 Finally, you can permanently enable selinux enforcing.  
Switching to selinux "enforcing".  
`vi /etc/crontab`  
```  
# enable selinux enforcing  
#@reboot root setenforce 0  
```  
restart your server.  
`reboot` ou `init 6`  
  
## 6.3  Show selinux errors.  
You find the selinux errors:  
`journalctl | grep ausearch`  
There are many because these errors are often the same.  
  
You must do for each error.  
```  
ausearch -c 'php-fpm' --raw | audit2allow -M my-phpfpm  
```  
The answer will be.  
```   
******************** IMPORTANT ***********************  
To make this policy package active, execute:  
  
semodule -i my-phpfpm.pp  
```  
Type the answer.  
`semodule -i my-phpfpm.pp`  
  
To redo a clean journalctl.  
`journalctl --user --flush --rotate --vacuum-time=1s`  
`journalctl --flush --rotate --vacuum-time=1s`  
