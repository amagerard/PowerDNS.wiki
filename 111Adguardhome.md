
[Home](../../TemplateVM/wiki/home)  
### RedHat10/Powerdns  
|[1- Network](./101Network)|[2- Pdns](./102Pdns)|[3- Mariadb](./103Mariadb)|[4- PowerAdmin](./104Poweradmin)|[5- PdnsRecursor](./105PdnsRecursor)|[6- Selinux](./106Selinux)|  
|:---|:---|:---|:---|:---|:---|  
|[7- GnomeShell](./107GnomeShell)|[8-Synoptic](./108Synoptic)|[09-ManageDns](./109ManageDns)|[10-Troubleshoots](./110Troubleshoots)|11-Adguardhome|  
  
# 11. Adguardhome.  
  
Install Adguard Home if you don't like ads or prohibited websites.  
  
Do not install AdGuard Home on a DNS server.  
For test platform only.  
  
The web interface for AdGuard Home V1.0.0 has been completely updated to look cleaner, more modern, and fully aligned with the rest of the AdGuard ecosystem.  
`https://github.com/AdguardTeam/AdGuardHome/releases/`  
  
## 11.1 Install.  
  
Not be root.  
  
__Create an AdGuard user__.  
`groupadd adguard`  
`useradd  -g adguard  -d /opt/AdGuardHome adguard`  
  
__Log in to adguard__.  
`su - adguard`  
  
__Download the latest version of AdGuardHome__.  
`wget -c https://github.com/AdguardTeam/AdGuardHome/releases/download/v1.0.0/AdGuardHome_linux_amd64.tar.gz`  
  
__Decompress AdGuardHome__.  
`tar xvzf AdGuardHome_linux_amd64.tar.gz -C /opt`  
  
__Add and edit a personal script__.  
This is to prevent AdGuardHome from launching as root.  
`vi run.sh`  
```  
#!/bin/sh  
  
/usr/sbin/setcap 'CAP_NET_BIND_SERVICE=+eip CAP_NET_RAW=+eip' /opt/AdGuardHome/AdGuardHome  
#su - adguard  
/opt/AdGuardHome/AdGuardHome  "-s" "run"  
```  
`chmod +x  run.sh`  
__Exit the AdGuard user__.  
`exit`  
  
__Add and edit the script to launch AdGuardHome__.  
  
`vi /etc/systemd/system/AdGuardHome.service`  
```  
[Unit]  
Description=AdGuard Home: Network-level blocker  
ConditionFileIsExecutable=/opt/AdGuardHome/AdGuardHome  
  
After=syslog.target network-online.target  
  
[Service]  
StartLimitInterval=5  
StartLimitBurst=10  
  
ExecStart=/opt/AdGuardHome/run.sh  
  
WorkingDirectory=/opt/AdGuardHome  
  
User=adguard  
Group=adguard  
  
StandardOutput=journal  
StandardError=journal  
  
Restart=always  
  
RestartSec=10  
EnvironmentFile=-/etc/sysconfig/AdGuardHome  
  
  
[Install]  
WantedBy=multi-user.target  
```  
__Do not start the AdGuardHome service__.  
  
The first installation of AdGuardHome is in root mode.  
But first you need to open the firewall.  
`ufw allow in  proto tcp  from any to any  port   3000:3001`  
  
And also redirect DNS queries to AdGuardHome.  
That's the role of pdns-redirector.  
  
DNS requests that are not for the `ol26modk.com` domain are forwarded to 1.1.1.1.  
From now on, DNS requests not belonging to the `ol26modk.com` domain will be forwarded to port 5345.  
Port 5345 is the port AdGuard Home uses to listen for DNS requests.  
You will need to change the port to 5345 in the AdGuard Home configuration.  
  
`vi /etc/pdns-recursor/recursor.conf`  
  
```  
# forward-zones-recurse Zones .  
# By default, anything not listed above is returned as another DNS server.  
  forward_zones_recurse:  
  - zone: .  
    recurse: true  
    forwarders:  
    - 127.0.0.1:5345  
```  
`systemctl restart pdns-recursor`  
  
Run these two command lines as root.  
  
`/usr/sbin/setcap 'CAP_NET_BIND_SERVICE=+eip CAP_NET_RAW=+eip' /opt/AdGuardHome/AdGuardHome`  
  
`/opt/AdGuardHome/AdGuardHome  "-s" "run"`  
  
Leave the adguadhome process and find another computer for the setup.  
In this example, AdGuardHome is located on the server `192.168.90.41.`  
  
From another computer.  
`http://192.168.90.41:3000`  
You must change :  
- internet for another port as : 3001  
- DNS listen port as : 5345  
- give a username and password  
  
From another SSH console.  
See the AdGuardHome.yaml configuration.  
`more /opt/AdGuardHome/AdGuardHome.yaml`  
  
Return to the server for stop AdGuardHome.  
`CTRL + c ` for exit.  
  
`chown -R adguard:adguard /opt/AdGuardHome`  
  
Start the AdGuardHome service.  
`systemctl enable --now AdGuardHome.service`  
  
Open AdGuardHome.  
`http://192.168.90.41:3001`  
  
## 11.2 Open AdguardHome to https.  
  
Port 443 is already in use by poweradmin.  
This will be port 448 for HTTPS.  
  
You must have:  
- CA authority (already exists)  
- srv certificates (already exists).  
  
Go to [6.2.1 Generate ECC CA Authority .](../../TemplateVM/wiki/106Certificates)  
Go to [6.3.1 Generate ECC srv1 certificates . ](../../TemplateVM/wiki/106Certificates)  
  
Give permission to adguard.  
`setfacl  -m u:adguard:rx  /etc/pki/tls/certs/CA-ecc.crt`  
`setfacl  -m u:adguard:rx  /etc/pki/tls/certs/srv1-ecc.crt`  
  
`setfacl  -m u:adguard:rx  /etc/pki/tls/private/CA-ecc.key`  
`setfacl  -m u:adguard:rx  /etc/pki/tls/private/srv1-ecc.key`  
  
Stop the AdGuard Home service.  
`systemctl stop AdGuardHome`  
  
Log in to adguard.  
`su - adguard`  
`vi AdGuardHome.yaml`  
```  
tls:  
  enabled: true  
  server_name: ""  
  force_https: false  
  port_https: 448  
  port_dns_over_tls: 853  
  port_dns_over_quic: 853  
  port_dnscrypt: 0  
  dnscrypt_config_file: ""  
  allow_unencrypted_doh: false  
  certificate_chain: ""  
  private_key: ""  
  certificate_path: /etc/pki/tls/certs/srv1-ecc.crt  
  private_key_path: /etc/pki/tls/private/srv1-ecc.key  
  strict_sni_check: false  
```  
Exit the adguard user.  
`exit`  
  
Open port 448 in the firewall only to those you trust.  
  
Add ADGUARD  app.  
`vi /etc/ufw/applications.d/ufw-custom`  
  
```  
[ADGUARD]  
title=adguard  
description=adguard  
ports=448/tcp  
```  
Add the rule.  
`ufw allow in  from  192.168.80.0/29 to any  app adguard `  
  
Close port 3000:3001.  
`ufw status numbered`  
```  
[11] 3000:3001/tcp              ALLOW IN    Anywhere  
```  
`ufw delete 11`  
  
Do not restart the AdGuard Home service.  
`systemctl start AdGuardHome`  
  
  
Open AdguardHome to https:  
`https://192.168.90.41:448`  
  
  
__Warning__.  
The error message on the certificate.  
"certificates has no IP addresses; DNS-over-TLS won't be advertised via DDR".  
In most configurations, you can safely disregard it.  
  
__Change dns settings for France__.  
(prohibited, November 24, 2026 )  
Remove all quad9.  
  
Change dns upstream  
```  
https://dns.adguard-dns.com/dns-query  
https://cloudflare-dns.com/dns-query  
```  
Change Bootstrap DNS servers.  
```  
1.1.1.1  
2606:4700:4700::1111  
2606:4700:4700::1001  
```  
  
## 11.3 Update.  
  
__Log in to adguard__.  
`su - adguard`  
  
__Create update folder__.  
`mkdir update`  
  
__Download the latest version of AdGuardHome__.  
  
cd `update`  
`wget -c https://github.com/AdguardTeam/AdGuardHome/releases/download/v1.0.0/AdGuardHome_linux_amd64.tar.gz`  
  
__Exit adguard__.  
  
`exit`  
  
__Return to root__.  
__Stop service AdGuardHome__.  
`systemctl stop AdGuardHome`  
  
__Log in to adguard__.  
`su - adguard`  
  
__Extract AdGuardHome__.  
`cd update`  
`tar xvzf AdGuardHome_linux_amd64.tar.gz`  
  
__Move all files__.  
`cd ./AdGuardHome`  
`mv * ../..`  
  
__Exit adguard__.  
`exit`  
  
__Return to root__.  
__Run  AdGuardHome  manually__.  
`/opt/AdGuardHome/run.sh`  
`Ctrl C`to stop.  
  
__Change the owner of AdGuardHome.yaml__.  
`chown adguard:adguard /opt/AdGuardHome/AdGuardHome.yaml`  
  
__Restart the AdGuardHome service__.  
`systemctl restart AdGuardHome`  
  
__Check the status__.  
`systemctl status   AdGuardHome`  
  
__Check the listening port__  
`netstat -plnt  | grep AdGuardHome`  
```  
tcp6       0      0 :::448       :::*       LISTEN      3041/AdGuardHome  
```  
