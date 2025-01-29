[amagerard/Home](../../TemplateVM/wiki/home)  
### RedHat/Powerdns  
|[1- Network](./01Network)|[2- Pdns](./02Pdns)|[3- Mariadb](./03Mariadb)|[4- PowerAdmin](./04Poweradmin)|[5- PdnsRecursor](./05PdnsRecursor)|[6- Selinux](./06Selinux)|  
|:---|:---|:---|:---|:---|:---|  
|7- GnomeShell|[8-Synoptic](./08Synoptic)|[09-ManageDns](./09ManageDns)|[10-Update](./10Update)||  
  
  
# 7. Gnome-Shell.  
If you have set up the Gnome PowerShell graphics interface.  
See  [TemplateVM-GnomeShell](../../TemplateVM/wiki/10GnomeShell).  
  
Uninstalling GnomeShell.  
Restart without the graphical interface.  
`systemctl set-default multi-user.target`  
`reboot`  
  
 Before removing GnomeShell  you must install.  
`dnf groupinstall  'Minimal Install'`  
`dnf groupinstall  'Server'`  
  
Remove GnomeShell.  
`dnf groupremove  "Server with GUI"`  
  
Remove Firewalld.  
`dnf remove firewalld`  
  
Reinstall the missing packages.  
`dnf install setroubleshoot setools-console  wget open-vm-tools`  
