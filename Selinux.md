[Almalinux](/TemplateVM/wiki/home)  
### Almalinux/Powerdns  
|[1- Reseau](/PowerDNS/wiki/reseau)|[2- Pdns](/PowerDNS/wiki/pdns)|[3- Mariadb](/PowerDNS/wiki/mariadb)|[4- PowerAdmin](/PowerDNS/wiki/poweradmin)|  
|:---|:---|:---|:---|  
|[5- PdnsRecursor](/PowerDNS/wiki/pdns-recursor)|6- Selinux|[7- GnomeShell](/PowerDNS/wiki/gnome-shell)||  
  
  
  
# 6. Selinux.  
  
Voir [TemplateVM\selinux](/TemplateVM/wiki/selinux). Chapitre 4.2  
Ce que j'ai validé.  
Il se peut qu'il y en ait d'autres.  
```vim  
systemctl start httpd  
ausearch -c 'httpd' --raw | audit2allow -M my-httpd  
semodule -X 300 -i my-httpd.pp  
systemctl restart httpd  
  
systemctl start mariadb  
ausearch -c 'mariadbd' --raw | audit2allow -M my-mariadbd  
semodule -X 300 -i my-mariadbd.pp  
systemctl restart mysqld  
  
systemctl start pdns  
ausearch -c 'pdns_server' --raw | audit2allow -M my-pdnsserver  
semodule -i my-pdnsserver.pp  
semanage port -a -t dns_port_t -p udp 8669  
ausearch -c 'pdns_server' --raw | audit2allow -M my-pdns  
semodule -i my-pdns.pp  
setsebool -P nis_enabled 1  
ausearch -c 'pdns_server' --raw | audit2allow -M my-pdnsserver  
semodule -i my-pdnsserver.pp  
ausearch -c 'pdns/comm-main' --raw | audit2allow -M my-pdnscommmain  
semodule -i my-pdnscommmain.pp  
```  
Bien vérifier qu'il n 'y a plus de messages selinux dans le journal.  
  
  
Vérifier les services.  
```  
systemctl status mariadb  
systemctl status httpd  
systemctl status pdns  
systemctl status pdns-recursor  
```  
Pour terminer, redemarrer votre serveur dns.  
`reboot` ou `init 6`  
  