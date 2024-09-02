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
PfSense
(https://docs.netgate.com/pfsense/en/latest/general/index.html)