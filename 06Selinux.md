[HOME](../../TemplateVM/wiki/home)  
### RedHat9/Powerdns  
|[1- Network](./01Network)|[2- Pdns](./02Pdns)|[3- Mariadb](./03Mariadb)|[4- PowerAdmin](./04Poweradmin)|[5- PdnsRecursor](./05PdnsRecursor)|6- Selinux|  
|:---|:---|:---|:---|:---|:---|  
|[7- GnomeShell](./07GnomeShell)|[8-Synoptic](./08Synoptic)|[09-ManageDns](./09ManageDns)|[10-Update](./10Update)||  
  
# 6. Selinux.  
  
See  [TemplateVM-selinux](../../TemplateVM/wiki/04Selinux).  
  
## 6.1 Selinux Enforcing.  
Check that setroubleshoot is present.  
`rpm -qa| grep setroubleshoot`  
`rpm -qa| grep setools-console`  
If not present, it will have to be installed.  
`dnf install setroubleshoot setools-console`  
  
 selinux is permissive.  
`getenforce` 
```  
Permissive  
```  
Stop services.  
`systemctl stop nginx`  
`systemctl stop mariadb`  
`systemctl stop php-fpm`  
`systemctl stop pdns`  
`systemctl stop pdns-recursor`  
  
 ## 6.2 Manage selinux.  
  
You need 2 consoles as root.
  
Open the first console as root.  
`journalctl -f`  
or  
`journalctl -t setroubleshoot`  
or  
`journalctl | grep ausearch`  
  
Open the second console as root.  
You launch the selinux commands.  
  
## 6.3 Troubleshooting alerts.  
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

But this is not enough.  
Selinux blocks access to web applications.  
You must redo exactly all operations on the web interface and check for selinux errors in the log.  

  
## 6.4  Selinux enforcing.  
If you managed to delete all the selinux messages, I say congratulations.  

Switching to selinux "enforcing".  
`vi /etc/crontab`  
```  
# enable selinux enforcing  
#@reboot root setenforce 0  
```  
restart your server.  
`reboot` ou `init 6`  

## 6.5 Selinux garbage files.  
Selinux creates files that start with `my-<..> .pp`.  
I didn't find the reason why and whose fault it is.  
I delete all these files.  
`cd /`  
`find . -name my-"*".pp -exec rm {} \;`  

  

