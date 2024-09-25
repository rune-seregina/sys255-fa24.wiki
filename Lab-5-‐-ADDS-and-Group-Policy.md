**Objective** <br></br>
In this lab, I practiced using Active Directory to create Organization Units (OUs), created group policies, and applied policy settings to groups/computers in my new OU. 
***
**Vocab:**
* schema:
* OU:
* Default Domain Policy:
* Group Policy:
* Authenticated Users:
***
**Resources used:**
* cyber.local architecture: basic routed network: <br></br>
![image](https://github.com/user-attachments/assets/132438ac-d50c-4038-947d-39930034ccac) <br></br>
* Microsoft Active Directory <br></br>
![image](https://github.com/user-attachments/assets/98b6accd-aa93-41b4-9ab2-2cf9bb881fc4)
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

***
**How to change default password policy**
* Default Domain Policy > Edit > Computer Configuration > Policies > Windows Settings > Security Settings > Account Policies > click Password Policy.
* Here is a link: https://support.intermedia.com/app/articles/detail/a_id/11029/~/how-do-i-change-the-default-password-policy-in-my-active-directory-to-meet
*** 
** Policy locations** <br></br>
Nuking the recycle bin <br></br>
* (In Group Policy Management Editor): User Configuration > Administrative Temp > Desktop > Remove Recycle Bin from Desktop > Enable
Disable Last Login <br></br>
* (In Group Policy Management Editor): Computer Configuration > Policies > Windows Settings > Security Settings > Security Options > Interactive Logon: Don't Display Last Signed in properties
***
**gpresult**
***
**Troubleshooting**
* x
***

**Reflection** <br></br>
x