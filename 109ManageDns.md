  
[Home](../../TemplateVM/wiki/home)  
### RedHat10/Powerdns  
|[1- Network](./101Network)|[2- Pdns](./102Pdns)|[3- Mariadb](./103Mariadb)|[4- PowerAdmin](./104Poweradmin)|[5- PdnsRecursor](./105PdnsRecursor)|[6- Selinux](./106Selinux)|  
|:---|:---|:---|:---|:---|:---|  
|[7- GnomeShell](./107GnomeShell)|[8-Synoptic](./108Synoptic)|09-ManageDns|[10-Troubleshoots](./110Troubleshoots)|[11-Adguardhome](./111Adguardhome)|  
  
# 9 ManageDns.  
## 9.1 Prerequisites.  
__Warning__:  
This is PowerAdmin version 4.4.3.  
  
- You have a domain.  
- You known your network.  
- You know who your messaging server is for your domain.  
## 9.2 Example.  
See the  [Synoptic](../PowerDNS/wiki/108Synoptic).  
## 9.3 Create a domain.  
### 9.3.1 Access to the DNS management URL.  
`https://192.168.90.41/poweradmin`  
  
First, specify a user who has administrator rights.  
```  
Username  
Fullname  
Email address  
Password  
Access template  
Enabled  
Click  on "Add User"  to validate.  
```  
Log in with your user account.  
  
### 9.3.2 Add a master zone.  
```  
Add master zone  
Zone name : ol26modk.com  
Type      : master  
  
Click  on "Add zone"  to validate.  
```  
Forward Zones.  
```  
Name           Type     Records    Owner              Full name  
ol26modk.com   master    1         <your username>    <Your username>  [PTR][edit][delete]  
```  
## 9.4 Add several reverse zones.  
We have to create the reverse zones.  
Reminder.  
```  
SRVAD  192.168.40.0/24  
RADIUS 192.168.50.0/24  
SRV    192.168.60.0/24  
MYSQL  192.168.70.0/24  
USERS  192.168.80.0/24  
DNS    192.168.90.O/24  
 ```  
The name of the reverse zones  is written `<subnet IP inverted>.in-addr.arpa`.  
```  
Name    Subnet           Reverse zone  
 SRVAD  192.168.40.0/24   40.168.192.in-addr.arpa  
 RADIUS 192.168.50.0/24   50.168.192.in-addr.arpa  
 SRV    192.168.60.0/24   60.168.192.in-addr.arpa  
 MYSQL  192.168.70.0/24   70.168.192.in-addr.arpa  
 USERS  192.168.80.0/24   80.168.192.in-addr.arpa  
 DNS    192.168.90.O/24   90.168.192.in-addr.arpa  
 ```  
Click on Reverse Zones.  
Add a master zone.  
 ```  
Add master zone  
Zone name : 40.168.192.in-addr.arpa  
Type      : master  
  
Click  on "Add zone"  to validate.  
```  
Click on  Reverse Zones.  
```  
Name                     Type     Records    Owner              Full name  
40.168.192.in-addr.arpa  master    1         <your username>    <your username>    [edit][delete]  
50.168.192.in-addr.arpa  master    1         <your username>    <your username>    [edit][delete]  
60.168.192.in-addr.arpa  master    1         <your username>    <your username>    [edit][delete]  
70.168.192.in-addr.arpa  master    1         <your username>    <your username>    [edit][delete]  
80.168.192.in-addr.arpa  master    1         <your username>    <your username>    [edit][delete]  
90.168.192.in-addr.arpa  master    1         <your username>    <your username>    [edit][delete]  
ol26modk.com             master    1         <your username>    <your username>    [edit][delete]  
```  
 ## 9.5 Add a record.  
 Reminder.  
 ```  
Name        Server        IP                     Dns name  
MYSQL       Daloradius    192.168.70.41/24       daloradius.ol26modk.com  
RADIUS      Freeradius    192.168.50.41/24       freeradius.ol26modk.com  
USERS       Station1      192.168.80.1/24        station1.ol26modk.com  
SRV         Hermes        192.168.60.41/24       hermes.ol26modk.com  
                                                  mail.ol26modk.com  
                                                  smtp.ol26modk.com  
                                                  imap.ol26modk.com  
                                                  MX ol26modk.com  
SRV          Wikijs       192.168.60.50/24       wikijs.ol26modk.com  
SRV          Openldap     192.168.60.70/24       openldap.ol26modk.com  
  
DNS          Dns1         192.168.90.41/24       dns1.ol26modk.com  
```  
### 9.5.1 Example type A.  
Add daloradius server 192.168.70.41 `daloradius.ol26modk.com`.  
  
Go to "Home", then "Forward Zones" edit `ol26modk.com`.  
```  
Home / Zones  
Forward Zones  
  
Name                     Type     Records    Owner              Full name  
ol26modk.com             master    1         <your username>    <your username>    [edit][delete]  
```  
Edit.  
Add record.  
Enter daloradius Type A  with his IP.  
```  
Name                 Type            Content               Priority             TTL  
daloradius  IN       A             192.168.70.41                                86400  
Check Add PTR.  
Add Record   or  Add another record.  
```  
### 9.5.2 Example type CNAME.  
Add hermes server 192.168.60.41  `hermes.ol26modk.com`.  
Add CNAME `mail.ol26modk.com`  hermes server 192.168.60.41.  
Add CNAME `smtp.ol26modk.com`  hermes server 192.168.60.41.  
  
Go to "Home", then "List zones" edit `ol26modk.com`.  
```  
Home / Forward Zones  
Forward Zone  
  
Name                     Type     Records    Owner              Full name  
ol26modk.com             master    1         <your username>    <your username>    [edit][delete]  
```  
Edit.  
Add record.  
Enter hermes Type A  with his IP.  
The registration for Hermes may have already been completed.  
```  
Name                 Type            Content               Priority               TTL  
hermes        IN       A             192.168.60.41                                86400  
.ol26modk.com  
Check Add PTR.  
Add Record or Add another record.  
```  
Enter `mail.ol26modk.com`  Type CNAME  with his hermes dns name.  
```  
Name           Type            Content               Priority               TTL  
mail          CNAME          hermes.ol26modk.com                            86400  
.ol26modk.com  
Add records    or add another record.  
```  
Enter `smtp.ol26modk.com`  Type CNAME  with his  hermes dns name.  
```  
Name           Type            Content               Priority               TTL  
smtp          CNAME          hermes.ol26modk.com                            86400  
.ol26modk.com  
Add Record     Add also reverse record  
```  
### 9.5.3 Example type MX.  
Who is the messaging server for the domain `ol26modk.com`.  
Go to "Home", then "Forward Zones" edit `ol26modk.com`.  
```  
Home  
Forward Zones.  
  
Name                     Type     Records    Owner              Full name  
ol26modk.com             master    1         <your username>    <your username>    [edit][delete]  
```  
Edit  
Add record.  
  
Enter server MX for the domain `ol26modk.com`.  
```  
Name                  Type            Content               Priority               TTL  
ol26modk.com           MX           hermes.ol26modk.com                            86400  
.ol26modk.com  
Add records  
```  
### 9.5.4 Example type NS.  
Who is the dns server for the domain `ol26modk.com`.  
Go to "Home", then "Foward Zones" edit `ol26modk.com`.  
```  
Home / Forward Zones  
Forward Zones  
  
Name                     Type     Records    Owner              Full name  
ol26modk.com             master    1         <your username>    <your username>    [edit][delete]  
```  
Edit.  
Add Record.  
Enter Server NS for the domain `ol26modk.com`.  
```  
Name                  Type            Content                Priority               TTL  
<nothing>             NS            dns1.ol26modk.com                             86400  
  
Add Records  
```  
## 9.6 Pdnsutil.  
View the errors.  
`pdnsutil check-zone ol26modk.com`  
View zone records.  
`pdnsutil list-zone ol26modk.com`  
  
## 9.7 Check the dns name.  
Open a terminal console.  
```  
dig  daloradius.ol26modk.com  A  
;; ANSWER SECTION:  
daloradius.ol26modk.com. 86400  IN      A       192.168.70.41  
;; SERVER: 192.168.90.41#53(192.168.90.41) (UDP)  
  
dig mail.ol26modk.com  A  
;; ANSWER SECTION:  
mail.ol26modk.com.      86400   IN      CNAME   hermes.ol26modk.com.  
hermes.ol26modk.com.    86400   IN      A       192.168.60.41  
;; SERVER: 192.168.90.41#53(192.168.90.41) (UDP)  
  
dig smtp.ol26modk.com  A  
;; ANSWER SECTION:  
smtp.ol26modk.com.      86400   IN      CNAME   hermes.ol26modk.com.  
hermes.ol26modk.com.    86400   IN      A       192.168.60.41  
;; SERVER: 192.168.90.41#53(192.168.90.41) (UDP)  
  
dig ol26mmodk.com MX  
;; QUESTION SECTION:  
;ol26modk.com.                  IN      MX  
  
;; ANSWER SECTION:  
ol26modk.com.           86400   IN      MX      0 hermes.ol26modk.com.  
;; ADDITIONAL SECTION:  
hermes.ol26modk.com.    86400   IN      A       192.168.60.41  
dig ol26modk.com  
;; AUTHORITY SECTION:  
ol26modk.com.           86400   IN      SOA     dns1.ol26modk.com. hostmaster.ol26modk.com.  
  
 Reverse DNS lookup using an IP address.  
 dig -x 192.168.60.50 or dig -x 192.168.60.50 +short  
 wikijs.ol26modk.com  
  
  
  
  
  
  
