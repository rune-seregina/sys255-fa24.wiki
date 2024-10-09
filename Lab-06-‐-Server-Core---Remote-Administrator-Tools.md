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
**Sales Mapping**
* **Configure Drive Mapping**
* Right-click on the domain or organizational unit where you want to apply the policy and select "Create a GPO in this domain, and Link it here"[4](https://blog.netwrix.com/group-policy-management).
* Name the new GPO "Sales Drive Mapping" and click OK.
* Right-click the newly created GPO and select "Edit" to open the Group Policy Management Editor[5](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/group-policy/group-policy-management-console).
* Navigate to User Configuration > Preferences > Windows Settings > Drive Maps.
* Right-click in the right pane and select New > Mapped Drive.
* In the New Drive Properties window, configure the following:
* * Action: Create
* * Location: \FS01\Sales
* * Reconnect: Checked
* * Label: Sales Share (optional)
* * Drive Letter: S:
* * Hide/Show this drive: Show this drive
* * Hide/Show all drives: No change
* **Set Up Item-Level Targeting**
* In the New Drive Properties window, switch to the Common tab.
* Check the box for "Item-level targeting" and click the "Targeting..." button.
*In the Targeting Editor, click "New Item" and select "Security Group".
* In the "Group" field, enter "Sales-Users" or use the browse button to select the group.
* Click OK to close the Targeting Editor, then OK again to close the New Drive Properties window.
***
**Troubleshooting**
* Maybe this was intentional, but FS01 did not show up in my "Networks" tab on either wks02 or ad02. However, I verified the existence of the share on FS01 by remote-connecting into it from ad02 using Powershell (Enter-PSSession -ComputerName FS01-RUNE), as shown below. Then, I tried the path "\\FS01-RUNE\Sales" to access the Share on wks02. <br></br>
![image](https://github.com/user-attachments/assets/4576ffae-7b77-4059-a74e-561d5ab01cd3) <br></br>

***
**Reflection** <br></br>
x