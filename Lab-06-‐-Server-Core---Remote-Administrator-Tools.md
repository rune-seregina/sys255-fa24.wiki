**Objective** <br></br>
x 
***
**Vocab:**
* x
***
**Resources used:**
* x
***
**IP Assignments:**
* WAN IP (synonymous with fw interface 1/em0): 10.0.17.112/24
* LAN IP (synonymous with fw interface 2/em1): 10.0.5.2/24
* wks01-rune IP: 10.0.5.100/24 (or as assigned by DHCP)
* wks01/ads01/dhcp01 default gateway: 10.0.5.2/24
* dns: 10.0.5.5/24
* ad01-rune ip: 10.0.5.5/24
* dhcp01-rune ip: 10.0.5.3/24
***
**Accounts:**
* wks01: rune.seregina@rune
* wks01: rune.seregina-adm@rune
* wks01: alice@rune
* wks01: bob@rune
* wks01: charlie@rune
* ad01: rune\administrator
* dhcp01: rune@dhcp01
***
**Using sconfig**
* Change network configuration: 8) network settings > 1) select available network adapters > 1) set adapter network address > set IP, netmask, default gateway. Select 2) Set DNS servers to add DNS
* Change hostname: 2) Computer Name
* Change Domain: 1) Domain/Work group > d for domain > type domain name (rune) > type in admin user in user\domain format (rune\rune.seregina-adm) > type in admin password
***
**Add RSAT to FS01 via AD02**
* Add Roles and Features > Select Features > Remote Server Administration Tools > Role Administration Tools > File Services Tools > File Server Resource Manager Tools
* Add Roles and Features > Server Roles > File and Storage Services > File Server Resource Manager
***
**netsh**
* netsh advfirewall firewall set rule group=”Remote File Server Resource Manager Management” new enable=yes
***
**Troubleshooting**
* x
***
**Reflection** <br></br>
x