**Objective** <br></br>
In this lab, 
***
**Vocab:**
* x
***
**Resources used:**
* cyber.local architecture: basic routed network: <br></br>
![image](https://github.com/user-attachments/assets/132438ac-d50c-4038-947d-39930034ccac) <br></br>
***
**IP Assignments:**
* WAN IP (synonymous with fw interface 1/em0): 10.0.17.112/24
* LAN IP (synonymous with fw interface 2/em1): 10.0.5.2/24
* wks01-rune IP: 10.0.5.100/24 (or as assigned by DHCP)
* wks01/ads01/dhcp01 default gateway: 10.0.5.2/24
* dns: 10.0.5.5/24
* ad01-rune ip: 10.0.5.5/24
* dhcp01-rune ip: 10.0.5.3
***
**Accounts:**
* wks01: rune.seregina@rune
* wks01: rune.seregina-admrune
* ad01: rune\administrator
* dhcp01: rune@dhcp01
***
**Troubleshooting**
* At first, DHCP was giving me "DHCP failed with exit code 1" errors when trying to start DHCPD. To fix this, I ended up stopping and restarting DHCPD which showed me where the error was when I ran the journalctl -xe command, where it pointed me to a missing semicolon in my config file. When I fixed this, the problem was resolved.
* When changing WKS-01 over to automatic IP configuration, DHCP was not yet enabled. To fix this, I checked the "firewall-cmd --list-all" command to see that DHCP was not properly added to the services. I realized that the first time I reloaded the firewall I used "firewall-cmd --restart" instead of the correct syntax, "firewall-cmd --reload".
* Neither the /var/log/messages nor the /var/log/secure directories existed on dhcp01, even with elevated privileges. Instead, I used "systemctl status dhcpd" to find information on dhcpd and "journalctl -u sshd" to find information on ssh.
***

**Reflection** <br></br>
x