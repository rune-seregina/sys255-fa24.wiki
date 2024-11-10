**Objective** <br></br>
To add onto my practice Bash scripting, I aimed to gain familiarity with the Windows scripting language, PowerShell, to augment my system administration skills. Using PowerShell, I created and executed some simple scripts with parameters, and practiced executing remote PowerShell commands. <br></br>

**Vocab:**
* Alias: 
* Cmdlet:
* Array
* Split
***
**Resources used:**
* My Network Diagram (Last Update: Lab 05): 
![image](https://github.com/user-attachments/assets/e25a46f8-2595-4832-b058-c2e6fa49fbbd)
* SYS Labs: https://docs.google.com/document/d/1fGtUcwb7131nRH1fk4nGSGXXOA4GkZb4n1snCJmlGeU/edit#heading=h.23gysb7e448l <br></br>
***
**IP Assignments:**
* WAN IP (synonymous with fw interface 1/em0): 10.0.17.112/24
* LAN IP (synonymous with fw interface 2/em1): 10.0.5.2/24
* wks02-rune IP: 10.0.5.150/24 (or as assigned by DHCP)
* wks02/ad02/dhcp02/fs01/web01 default gateway: 10.0.5.2/24
* wks02/dhcp02/fs01/web01 dns: 10.0.5.6
* ad02-rune ip: 10.0.5.6/24
* dhcp02-rune ip: 10.0.5.4/24
* fs01-rune ip: 10.0.5.8/24
* blog01-rune ip: 10.0.5.22/24
***
**Accounts:**
* ad02-rune: rune\Administrator (password A)
* rune.local: rune.seregina (password A)
* rune.local: rune.seregina-adm (password A)
* rune.local: alice (password A)
* rune.local: bob (password A)
* dhcp-1-rune: rune (password A)
* fs01-rune: Administrator (password B)
* web01-rune: rune (password A)
***
**PowerShell Commands**
* Write-Host
* Get-Content
* Set-Alias
* * -Name
* * -Value
* Set-ExecutionPolicy
* * -Scope
* Resolve-DnsName
* Select-Object
* Get-ADComputer
* Enter-PSSession
* * -ComputerName
* * -ScriptBlock
***
**Troubleshooting**
* No troubleshooting here!
***
**Reflection** <br></br>
x