**user and group setup** <br></br>
adduser [username] <br></br>
* adds a user
passwd [username] <br></br>
* set a password
groupadd [group name]<br></br>
* adds a group
usermod -aG [group] [username] <br></br>
* add user to group
***
**changing ownership and file permissions** <br></br>
chown [user:group] [file(s)] <br></br>
* change ownership of file
* https://linuxize.com/post/linux-chown-command/
chgrp [group] [file] <br></br>
* change group ownership of a file
* https://www.geeksforgeeks.org/chgrp-command-in-linux-with-examples/
chmod [3 digit code] [file]
* change access permissions
* https://ss64.com/bash/chmod.html < calculator for perms, very helpful!