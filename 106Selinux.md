  
[Home](../../TemplateVM/wiki/home)  
### RedHat10/Powerdns  
|[1- Network](./101Network)|[2- Pdns](./102Pdns)|[3- Mariadb](./103Mariadb)|[4- PowerAdmin](./104Poweradmin)|[5- PdnsRecursor](./105PdnsRecursor)|6- Selinux|  
|:---|:---|:---|:---|:---|:---|  
|[7- GnomeShell](./107GnomeShell)|[8-Synoptic](./108Synoptic)|[09-ManageDns](./109ManageDns)|[10-Troubleshoots](./10Troubleshoots)|[11-Adguardhome](./111Adguardhome)|  
  
# 6. Selinux.  
  
See  [TemplateVM-selinux](../../TemplateVM/wiki/104Selinux).  
  
## 6.1 Selinux Enforcing.  
Check that setroubleshoot is present.  
`rpm -qa| grep setroubleshoot`  
`rpm -qa| grep setools-console`  
If not present, it will have to be installed.  
`dnf install setroubleshoot setools-console`  
  
 Selinux is enforcing.  
`setenforce  1`  
`getenforce`  
```  
enforcing  
```  
Stop services.  
`systemctl stop nginx`  
`systemctl stop mariadb`  
`systemctl stop php-fpm`  
`systemctl stop pdns`  
`systemctl stop pdns-recursor`  
  
Clean journal.  
`journalctl --user --flush --rotate --vacuum-time=1s`  
`journalctl --flush --rotate --vacuum-time=1s`  
  
 ## 6.2 Troubleshooting alerts.  
  
Open a console as root.  
`journalctl -f`  
or  
`journalctl -t setroubleshoot`  
or  
`journalctl | grep ausearch`  
  
  
Open another console as root.  
  
## 6.3 Troubleshooting alerts (2).  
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
  
Redo a clean journal.  
`journalctl --user --flush --rotate --vacuum-time=1s`  
`journalctl --flush --rotate --vacuum-time=1s`  
  
Repeat for the next service.  
  
  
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
Since I switched to Redhat, selinux has been behaving strangely.  
  
  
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
