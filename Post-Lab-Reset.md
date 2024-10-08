What's different? <br></br>

**vmware name‎** ‎  ‎ ‎‎ ‎ ‎ |‎ ‎  **configured hostname**<br></br>
ad-assessment‎ ‎ ‎ ‎ ‎ | ‎‎  ad02-rune <br></br>
dhcp-assessment‎ | ‎‎  dhcp02-rune <br></br>
wks-assessment‎ ‎ ‎‎ |‎ ‎  wks02-rune <br></br>
fw-assessment‎ ‎ ‎ ‎ ‎ | ‎‎  fw02-rune <br></br>
***
**ad02 Requirements**<br></br>
* Hostname = ad02-rune
* IP = 10.0.5.6 /24
* Gateway = fw02’s LAN interface (10.0.5.2)
* Initial DNS =  fw02’s LAN interface (10.0.5.2)
* named domain regular (rune.seregina) user and named domain admin (rune.seregina-adm) user
***
**dhcp02 Requirements**<br></br>
* Hostname =  dhcp02-rune
* IP = 10.0.5.4
* Netmask = 255.255.255.0
* Gateway = fw02’.s LAN interface (10.0.5.2)
* DNS = Local DNS Server IP (10.0.5.6)
* Search domain = rune.local
* Has a named sudo user called rune
* DHCP Scope is 150-175, and using default leases
***
**wks02 Requirements** <br></br>
* Hostname = wks02-yourname
* Eventual IP = Automatically assigned IP configurations via DHCP
* Joined to your name.local AD domain

