**Resources used:**
* cyber.local architecture: basic routed network: <br></br>
![image](https://github.com/user-attachments/assets/132438ac-d50c-4038-947d-39930034ccac) <br></br>
* new local admin account tutorial: https://docs.google.com/document/d/1mnjUIZ1UqK6Klw2ZKlOs8Gf7nMETFqud6lb-eIyD2HE/edit#heading=h.guaw6r7wcr5j

**Setting up a firewall:**
* 2 network interfaces: 1 to WAN (upstream) and 1 to LAN
* using PfSense: assign correct interfaces to WAN and Lan (ex. em0 and em1) in "Assign Interfaces" menu
* cross-reference MAC addresses for assurance
* set interface IP addresses (default gateway for WAN and LAN address for LAN)