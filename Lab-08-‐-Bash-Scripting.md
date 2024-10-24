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
* SYS Labs: https://docs.google.com/document/d/1fGtUcwb7131nRH1fk4nGSGXXOA4GkZb4n1snCJmlGeU/edit#heading=h.23gysb7e448l <br></br>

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
* Explanation: I use Awk to parse /etc/group and /etc/passwd. '{print}' specifies which lines of text awk should be parsing for in the particular file. For the first awk command I printed for " group:" " groupid:" and " members:". $[1-9] denotes groups of non-whitespace characters. So I was parsing for the first ($1), third ($3) and fourth ($4) words in /etc/group and used grep to find users in the "wheel" group (Linux's administrator group). In the second awk command, I printed  " name:" " uid:" " groupid:" " homedir: and " shell:" and parsed for $1, $3, $4, $6, and $7, respectively, in the /etc/passwd directory.
***
**tree**
* ![image](https://github.com/user-attachments/assets/4dcb0726-57d4-42ec-9636-285d4fb5ebaa)
* Explanation: A tool for visually displaying directory structure of a file system.
***
**loops/pingsweeper.sh**
* ![image](https://github.com/user-attachments/assets/45219f23-e629-4ef6-8f0a-472f27e134c3)
* ![image](https://github.com/user-attachments/assets/5d441b8b-7af5-44f8-8d60-8721c2854087)
* ![image](https://github.com/user-attachments/assets/42bc7788-191e-49aa-bf55-91e2666eea1a)
* Explanation: "seq" in Linux is used to generate a list of numbers and is the basis of my pingsweeper bash script. In this script, the variable $i is defined as the sequence of numbers 1-10 (line 2). Then, "do" tells the script to run a loop of the command, since we need it to run 10 times with different numbers 1-10 (line 3). IP_ADDRESS is defined as 192.168.4.$i (line 4). The script displays text to show that it is running a ping command, then executes said ping command once to the variable $IP_ADDRESS (line 5 & 6). In order to filter out unsuccessful pings, I string together a grep for "64 bytes" (the response size of a ping) and the ping request itself (line 6). "done" denotes the end of a loop (line 7). The output displays 1 ping to 192.168.4.1-192.168.4.10, only displaying further text if the ping was successful (as seen in 192.168.4.3-192.168.4.8 but not 1,2,9, or 10).
***
**nslookup.sh**
* ![image](https://github.com/user-attachments/assets/cb957263-f44d-43c5-b04e-d4e30fb14f55)
* ![image](https://github.com/user-attachments/assets/bb696428-6b48-410f-a9f1-4d0809b5f8f7)
* Explanation: Now, $i is defined as a sequence between 1-150 (because 150 is the last named IP address on my network).  Another loop is denoted using "do" and "done" (lines 4 & 11). Now, IP_ADDRESS is defined as 10.0.5.$i (line 5). A new variable named $OUTPUT is defined as $(nslookup $IP_ADDRESS 2>&1, where 2>&1 denotes redirection of standard error to standard output (line 6). The next few lines show an if/then statement which says that if grep is able to extract "name = " from $OUTPUT, then $OUTPUT should be displayed (side note, the grep -q flag is to grep "quietly" or to not display any sort of error or text if grep does not work) (lines 7-10). The output of this script displays all the hostnames existing between the IP addresses 10.0.5.1 and 10.0.5.150.
***
**nslookup.sh with input parameter**
* ![image](https://github.com/user-attachments/assets/b1d9b405-f733-498b-8e93-c23c3286f746)
* ![image](https://github.com/user-attachments/assets/250c2dc0-6676-4897-aa80-33d742a07ffb)
* Explanation: A small tweak was made to the original script, which now says variable NETWORK_PREFIX is equal to $1, which is a positional parameter to be filled in upon file execution. So, there is no IP address range given in the script and now the script will run nslookup on x.x.x.1-x.x.x.150 where x.x.x is denoted upon execution, as shown when I run the command as bash nslookup.sh 10.0.5
***
**nmap bash script v1: parameters**
* ![image](https://github.com/user-attachments/assets/a701eb37-6c1b-42a6-83d8-ee4f832e3cc9)
* ![image](https://github.com/user-attachments/assets/0cc00424-a570-45f8-8c2d-f135225bf3c8)
* Explanation: This bash script uses parameters to execute a command using the nmap tool. The first positional parameter is the TARGET_NETWORK, while the second parameter is actually a list of all parameters (denoted by @) starting at parameter 2 called NMAP_OPTIONS (lines 3-4). The reason I set up the second variable to allow multiple inputs is because nmap scans often use multiple flags (ex. -sS -vv). There is then a line of texts reading "Running nmap scan with parameters: $NMAP_OPTIONS $TARGET_NETWORK" (line 6) before the script actually executed the nmap command with the specified parameters on the last line. The user inputs the target network and parameters upon execution, as shown when I ran the command "bash nmapparameters.sh 10.0.5.0/2 -Ss -vv", which yielded an output text of the echo command I had in my script followed by the usual nmap scan and text.
***
**nmap bash script v2: no parameters**
* ![image](https://github.com/user-attachments/assets/be03ef5c-3615-45d2-bda8-012f6ac8c916)
* ![image](https://github.com/user-attachments/assets/b36337ad-c99e-42e4-a9b3-eb51547ce9c0)
* Explanation: This other variation shows a bash script without positional parameters, where the user selects the option they want after executing the script. In this case, I set up 7 different scan options prefaced by text asking users to select which scan option they would like to run (lines 3-15). Then, I use a "case' statement to simplify the conditional, aka map each option to its corresponding nmap flag (lines 17-41). Finally, I allowed the option for the user to input any extra flags they wanted before initiating the scan based on the given variables. The output cycles the user through different options and then runs the scan much like the first script.
***
**Troubleshooting**
* No troubleshooting here!
***
**Reflection** <br></br>
I liked this lab a lot, I like the idea of scripting and it was a much needed introduction and opportunity to practice and learn some bash basics. I can definitely see myself using this information in the future!