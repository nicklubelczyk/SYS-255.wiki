### DHCP
Dynamic Host Configuration Protocol, and is used in a network to automatically assign IP addresses as well as subnet mask, gateway, and dns to a device who connects to the network without needing to configure it. It also has a certain time it is allotted an IP, called a "lease time", where once it runs out it will be assigned a new IP.

### Helpful Commands Used:
* vi or vim, very helpful tool to edit files on the command line
* systemctl - used to start different programs and also check it status
* firewall-cmd - used to look and edit the firewall settings on linux
* journalctl - used to look at the logs of programs
* 

### Problems I Had With This Lab:
* downloading dhcp (sudo yum install dhcp) did not work and said it couldn't find "dhcp". Instead, I installed "dhcp-server" which worked and seemed to be the same thing with the same file configuration.
* The log's of dhcp were not in /var/log/messages, messages didn't even exist. Instead I used, journalctl -u dhcpd and I found the log that the lab was looking for.