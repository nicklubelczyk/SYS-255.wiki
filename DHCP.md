### DHCP
Dynamic Host Configuration Protocol, and is used in a network to automatically assign IP addresses as well as subnet mask, gateway, and dns to a device who connects to the network without needing to configure it. It also has a certain time it is allotted an IP, called a "lease time", where once it runs out it will be assigned a new IP.

### Research About DHCP
1. The first part of the DHCP handshake is the discover request, where the device sends a packet out to the network asking what DHCP servers are availbable. This means that DHCP server never broadcasts itself like RIP or OSPF, and instead the device does the broadcasting.
2. DHCP is very susceptible to Man-in-the-Middle attacks, called DHCP snooping, where a malicious attacker could intercept the DHCP request and send it's own leased IP to the target, allowing the attacker to now snoop on a targets network traffic.
3. DHCP can be either static or dynamic, where static leases are sent to devices like servers and are permanent, while dynamic leases are sent to devices like pcs and require the device to acquire a new IP every time it powers back on.

### Helpful Commands Used:
* vi or vim, very helpful tool to edit files on the command line
* systemctl - used to start different programs and also check it status
* firewall-cmd - used to look and edit the firewall settings on linux
* journalctl - used to look at the logs of programs

### Problems I Had With This Lab:
* downloading dhcp (sudo yum install dhcp) did not work and said it couldn't find "dhcp". Instead, I installed "dhcp-server" which worked and seemed to be the same thing with the same file configuration.
* The log's of dhcp were not in /var/log/messages, messages didn't even exist. Instead I used, journalctl -u dhcpd and I found the log that the lab was looking for.