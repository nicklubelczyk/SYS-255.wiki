This lab I configured my virtual firewall and virtual workstation with the champlain college network in order for my VM's to reach the internet and to function in their own local network. This included settings it's upstream WAN, LAN addresses, and configuring PfSense (the firewall we used). This would be a good lab to go back to whenever I need to configure I firewall.

Important notes about fw01
* My WAN IP (DON'T MESS UP): 10.0.17.106
* I did not set a root password during configuration

Helpful commands used in this lab:
* whoami
* hostname
* ipconfig
* tracert (-h to set max hops)

Tech Terms:
* PfSense - Operation system used as a firewall through a easy web interface that you can connect to on a local network, with the benefits of it being open sourced and needing no knowledge of FreeBSD, which is the distribution the Pfsense is built off of.

(https://docs.netgate.com/pfsense/en/latest/general/index.html)

* DHCP - used mostly for the automation of IP's and routing by assigning new devices that connect to the network new IP's and eliminates the need to assign them manually.

(https://learn.microsoft.com/en-us/windows-server/networking/technologies/dhcp/dhcp-top)

* CentOS (referenced in lecture but wasn't really elaborated on) - a Linux distribution which is popular and mainly used for web hosting because of it's apparent security, support, package management, extensive documentation, and control panel

(https://www.liquidweb.com/blog/what-is-centos/#:~:text=What%20is%20CentOS%20used%20for,OS%20used%20for%20web%20hosting.)