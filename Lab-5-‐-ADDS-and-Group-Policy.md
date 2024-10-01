**Objective** <br></br>
In this lab, I practiced using Active Directory to create Organization Units (OUs), created group policies, and applied policy settings to groups/computers in my new OU. 
***
**Vocab:**
* **schema:** blueprint that describes and contains formal definitions of every object class and attribute that can be created in an AD forest.
* **OU:** Organizational Unit- container objects in Active Directory that allows management of network resources (users, computers, and other objects)
* **Default Domain Policy:** default policy automatically created, representing the default policy that is applied to all domain controllers in the container. Best practices, only use default domain policy for account, account lockout, password settings.
* **Group Policy:** provides centralized, policy-based approach to system management that can be applied at different AD container levels, such as domains, sites or organizational units (OUs)
* **Authenticated Users:** In Active Directory, the Authenticated Users group includes all users who have successfully logged in with a valid username and password.
***
**Resources used:**
* cyber.local architecture: basic routed network: <br></br>
![image](https://github.com/user-attachments/assets/132438ac-d50c-4038-947d-39930034ccac) <br></br>
* Microsoft Active Directory <br></br>
![image](https://github.com/user-attachments/assets/98b6accd-aa93-41b4-9ab2-2cf9bb881fc4)
* SYS Labs: https://docs.google.com/document/d/1fGtUcwb7131nRH1fk4nGSGXXOA4GkZb4n1snCJmlGeU/edit#heading=h.hy017y8xp7fo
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
**How to change default password policy**
* Default Domain Policy > Edit > Computer Configuration > Policies > Windows Settings > Security Settings > Account Policies > click Password Policy.
* Here is a link: https://support.intermedia.com/app/articles/detail/a_id/11029/~/how-do-i-change-the-default-password-policy-in-my-active-directory-to-meet
*** 
**Policy locations** <br></br>
Nuking the recycle bin <br></br>
* (In Group Policy Management Editor): User Configuration > Administrative Temp > Desktop > Remove Recycle Bin from Desktop > Enable <br></br>

Disable Last Login <br></br>
* (In Group Policy Management Editor): Computer Configuration > Policies > Windows Settings > Security Settings > Security Options > Interactive Logon: Don't Display Last Signed in properties
***
**gpresult** <br></br>
* displays (group) policy results for a certain system, user, etc. /r displays summary data.<br></br>

**gpupdate**<br></br>
* update group policy settings
* /force DO IT NOW!!!
***
**Troubleshooting**
* First, I wanted to make my life easier and change the general password policy so that I could make simple passwords for alice, bob, and charlie, but even after finding where to change the policies I couldn't get it to stick :( still included where to change it in my lab journal
* Did not figure out why but I could not get /gpresult for alice to display "sys255-desktop" as alice's group policy. I did tons and tons of tweaking on Group Policy Manager, even making a "custom-desktop1" group to see if it would work or adding alice directly to the sys255-desktop. Eventually, after many reloads and tweaking, alice showed up for both "sys255-desktop" and "Default Domain Policy", likely due to some user management error when I was troubleshooting.
***
**Reflection** <br></br>
ADDS is a very difficult topic for me to understand, and I appreciate the practice that I got in this lab but I'm not sure that I got much out of it in terms of my understanding of ADDS. I do understand schema and and Microsoft Active Directory tree better from this lab. It was frustrating to not know what was wrong during my troubleshooting and never quite figuring out what my issue was.
***
**Environment Diagram** <br></br>
![SYS255-enviro drawio](https://github.com/user-attachments/assets/b85ecc95-2de2-49cf-ade7-fa4edd95894e)
**Initial Setup: Firewall and Windows configuration** <br></br>
fw01:<br></br>
* cabling - net adapter 1: sys255-wan, (create) net adapter 2: sys255-lan (check MAC addresses for cross-reference later)
* configure em0 and em1 - em0: 10.0.17.112/24 (upward gateway: 10.0.17.2, em1: 10.0.5.2/24 <br></br>

wks01:<br></br>
* change hostname: file explorer > this pc > properties > change settings > change > "To rename this computer..." < wks01-rune
* new local account: lusrmgr.msc > Username: rune.seregina-loc > Desc: new local admin acc > Password never expires > Double click new acc > Member of: WKS01-RUNE\Administrators > Logout/login
* Network config: ![image](https://github.com/user-attachments/assets/7f87a4de-73ce-45d1-8bb2-46d821789d23) <br></br>

fw01 gui <br></br>
* skip over setup wizard, leave the setting checked to override the DNS server on PPP/WAN
* System Wizard: General Information: Hostname: fw01-rune, Domain: rune.local, Primary DNS: 8.8.8.8, Secondary DNS: 1.1.1.1 <br></br>

checking my work <br></br>
* have fw01 ping champlain.edu. 
* run whoami, hostname, ipconfig /all, and ping google.com on wks01.
* navigate to champlain.edu from wks01
* tracert /h 3 champlain.edu from wks01

**ad01 setup**<br></br>
* cabling: netadapter 1=sys255-lan
* hostname: change to ad01-rune
* invoke server manager > network options. proper addressing: IP Address:  10.0.5.5, Netmask: 255.255.255.0, Gateway 10.0.5.2, DNS 10.0.5.2
* reboot!
* check networking: whoami, ping google <br></br>

adds <br></br>
* server manager > add roles and features > Active Directory Domain Services > restart destination server option<br></br>

promotion <br></br>
*  Select the link to Promote this server to a domain controller. 
* create a new forest: rune.local <br></br>

**dns record** <br></br>
* invoke dns manager (ad01/server manager/dns/ad01)
* DNS > ad01-rune.rune.local > forward lookup zones > rune.local > new host (A or AAAA)
* should already have entry for ad01-rune
* so for fw01, enter fw01-rune with the 10.0.5.2 IP address > Update associated PTR record to match
* DNS > ad01-rune.rune.local > reverse lookup zones > new zone > network id 10.0.5.x
* create PTR record for fw01-rune with the ip 10.0.5.2
* refresh view!

that's probably as far as i would get in class :P






