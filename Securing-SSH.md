**how to allow or deny access to SSH for a user on Rocky Linux** <br></br>
* vi /etc/ssh/sshd_config 
* PermitRootLogin no
* ![Screenshot 2024-09-19 141315](https://github.com/user-attachments/assets/4be2e3fd-f4b4-4316-80bc-02a73ac0d78a)
* failed log in attempts with access denied:
* ![image](https://github.com/user-attachments/assets/13a0bba2-222a-44f6-87af-4bf96de5796b)
* how to see the log
* should be in /var/log secure and grep "not met"
* here is the journalctl command
* ![Screenshot 2024-09-19 141605](https://github.com/user-attachments/assets/5597d936-6ff1-48e3-9688-c021bbaf3de8)
