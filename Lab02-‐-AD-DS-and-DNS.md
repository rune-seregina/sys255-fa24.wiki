**Objective**
In this lab, 

***

**Resources used:**
* cyber.local architecture: basic routed network: <br></br>
![image](https://github.com/user-attachments/assets/132438ac-d50c-4038-947d-39930034ccac) <br></br>
* How to rename workstation:
* * file explorer > this PC > Properties > Change Settings > Change > "To rename this computer..."

***

**IP Assignments:**
* WAN IP (synonymous with fw interface 1/em0): 10.0.17.112/24
* LAN IP (synonymous with fw interface 2/em1): 10.0.5.2/24
* ws-01 IP: 10.0.5.100/24
* ws-01 default gateway/dns: 10.0.5.2/24
* ad-01 ip: 10.0.5.5/24
* ad-01 default gateway/dns: 10.0.5.2/24

***

**Server Manager/Adding ADDS**
* manage> add roles and features > active directory domain services > restart destination server
* ADDS Configuration wizard > Add a new forest . rune.local 

**Important: DOMAIN admins with credentials in the Active Directory have power over everything in an AD domain. LOCAL admins with credentials stored locally in Windows OS have power over everything in a single OS.
***

**Troubleshooting**
* x

***

**Reflection** <br></br>
I 