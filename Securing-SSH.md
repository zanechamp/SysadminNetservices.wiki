Securing SSH is easy:
 First switch user to root
 Then nano the /etc/ssh/sshd_config file and change the line
   PermitRootLogin 
 from yes => no

Afterwards you won't be able to ssh into the system as the root user.

*Note If the system doesn't have rsyslog installed then you won't be able to view ssh logs easily. You can access /var/log/audit/audit.log   to get some information.