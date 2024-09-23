1. log into root on the machine using "sudo -i"
2. go into the editor of the SSH config file using "nano(or vi) /etc/ssh/sshd_config"
3. Change the value "PermitRootLogin" from yes to no, or type in "PermitRootLogin" if it doesn't exist
4. Save the file
5. restart SSH by running "systemctl restart sshd"

You have successfully disabled root login through SSH!