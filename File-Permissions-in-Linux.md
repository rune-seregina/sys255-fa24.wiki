**user and group setup** <br></br>
adduser [username] <br></br>

* adds a user <br></br>

passwd [username] <br></br>

* set a password <br></br>

groupadd [group name]<br></br>

* adds a group <br></br>

usermod -aG [group] [username] <br></br>

* add user to group <br></br>

***
**changing ownership and file permissions** <br></br>
chown [user:group] [file(s)] <br></br>

* change ownership of file <br></br>
* https://linuxize.com/post/linux-chown-command/ <br></br>

chgrp [group] [file] <br></br>

* change group ownership of a file <br></br>
* https://www.geeksforgeeks.org/chgrp-command-in-linux-with-examples/<br></br>

chmod [3 digit code] [file] <br></br>

* change access permissions <br></br>
* https://ss64.com/bash/chmod.html < calculator for perms, very helpful! <br></br>

***
**maintenance and checking perms** <br></br>
ls -ld <br></br>

* see permissions for a directory <br></br>

ls -l <br></br>

* see permissions for files in a directory <br></br>

