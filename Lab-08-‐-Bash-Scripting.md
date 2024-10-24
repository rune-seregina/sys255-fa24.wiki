**Objective** <br></br>
In this lab, I set out to gain familiarity with bash, which uses scripts to perform tasks. This included making a pingsweeper script to ping a range of IP addresses, an nslookup script to perform nslookup on a range of IPs within my network, and a nmap script to perform an nmap scan on a specified network. <br></br>

**Vocab:**
* Bash: Bourne-Again SHell, a CLI shell (user interface for accessing utilities of the OS) program/command language used by Linux for system administration, software development, or network engineering. It works by allowing users to write commands in a plain-text file that can be run as scripts by Bash. 
* Variables: are assigned values in programming languages. In Bash, variables are denoted by a $ placed before the variable name.
* Environment Variables: every time a new session starts, an OS will keep track variables defining system properties tied to that session, aka an environment. These environment variables are special variables that contain information about the current login session and are usually set by default during installation/user creation.
* Path Environment Variable: $PATH, tells a system where to look for executable files from the command line.
* Shebang: #!, the bash interpreter, telling the system which interpreter to use to parse the rest of the file. Using shebang means bash is no executable using ./(script_name), since we've already specified the use of bash: "#!/bin/bash"
* Awk: another Linux scripting language, for writing small programs to define and search for strings/patterns of text.
* Brace Expansion: a parameter expansion allowing users to specify multiple similar string parameters without typing them out individually.
* Input Parameters: aka Command Line Arguments. Positional parameters allow users to create a sort of "placeholder" parameter, ranging from $0-$9 in a single script. These parameters are supplied in the CLI during execution of the bash script instead of being placed directly in the script.
* Nmap: a Linux CLI tool for networking scanning.
***
**Resources used:**
* My Network Diagram (Last Update: Lab 05): 
![image](https://github.com/user-attachments/assets/e25a46f8-2595-4832-b058-c2e6fa49fbbd)
* SYS Labs: https://docs.google.com/document/d/1fGtUcwb7131nRH1fk4nGSGXXOA4GkZb4n1snCJmlGeU/edit#heading=h.23gysb7e448l
**Other Useful Bash Documentation**
* https://www.techrepublic.com/article/linux-101-what-are-environment-variables/
* https://docs.rockylinux.org/books/learning_bash/00-toc/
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
* web01-rune ip: 10.0.5.10/24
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
* **$PATH Variable**
* ![image](https://github.com/user-attachments/assets/2fbabc61-8df6-4b31-8144-69b2f9341b52)
* $PATH contains a string of directories seperated by ":", and allows any executable files within the specified directories to be run without listing the full path to those executables. What this means for the OS is that anytime a command is types in the CLI without a specified path, the OS searches for an executable with that name using $PATH. It starts from the beginning of the PATH, and once it finds an executable with a matching name, it executes that file.
***
**env**
* ![image](https://github.com/user-attachments/assets/f46cc962-1636-4b85-b7e1-b2826730562d)
* All environment variables, both the names and the current values for the log-in session.
***
**info.sh**
* ![image](https://github.com/user-attachments/assets/62b53843-24bb-4bea-8162-e9e38d240ec3)
* ![image](https://github.com/user-attachments/assets/82d4738e-1ac9-4c58-98cd-94cf01536674)
* Explanation: Using environment variables, I created a very basic Bash script to display some text, as well as some information including the Kernel Version, Linux Versions, and Currently Logged in Users.
* Kernel Version / command: uname -a display the name of the operating system (-a to print all information) / related env variables: SYSV3, sometimes LC_CTYPE, LC_MESSAGES, and NLSPATH.
***
**awk**
* ![image](https://github.com/user-attachments/assets/b88220ec-e18f-4f31-989e-7668ba5f1a93)
* explanation
* ![image](https://github.com/user-attachments/assets/4b437f1a-8b10-418a-a51b-cec7efe362c5)
* Explanation
***
**tree**
* ![image](https://github.com/user-attachments/assets/4dcb0726-57d4-42ec-9636-285d4fb5ebaa)
* explanation
***
**loops/pingsweeper.sh**
* ![image](https://github.com/user-attachments/assets/45219f23-e629-4ef6-8f0a-472f27e134c3)
* ![image](https://github.com/user-attachments/assets/5d441b8b-7af5-44f8-8d60-8721c2854087)
* ![image](https://github.com/user-attachments/assets/42bc7788-191e-49aa-bf55-91e2666eea1a)
* explanation
***
**nslookup.sh**
* ![image](https://github.com/user-attachments/assets/cb957263-f44d-43c5-b04e-d4e30fb14f55)
* ![image](https://github.com/user-attachments/assets/bb696428-6b48-410f-a9f1-4d0809b5f8f7)
* explanation
***
**nslookup.sh with input parameter**
* ![image](https://github.com/user-attachments/assets/b1d9b405-f733-498b-8e93-c23c3286f746)
* ![image](https://github.com/user-attachments/assets/250c2dc0-6676-4897-aa80-33d742a07ffb)
* explanation
***
**nmap bash script v1: parameters**
* ![image](https://github.com/user-attachments/assets/a701eb37-6c1b-42a6-83d8-ee4f832e3cc9)
* ![image](https://github.com/user-attachments/assets/0cc00424-a570-45f8-8c2d-f135225bf3c8)
* explanation
***
**nmap bash script v2: no parameters**
* ![image](https://github.com/user-attachments/assets/be03ef5c-3615-45d2-bda8-012f6ac8c916)
* ![image](https://github.com/user-attachments/assets/b36337ad-c99e-42e4-a9b3-eb51547ce9c0)
* explanation:
***
**Troubleshooting**
* No troubleshooting here!
***
**Reflection** <br></br>
I liked this lab a lot, I like the idea of scripting and it was a much needed introduction and opportunity to practice and learn some bash basics. I can definitely see myself using this information in the future!