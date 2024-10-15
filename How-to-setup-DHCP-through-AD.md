### Summary
This is how to set up a DHCP server remotely through a Domain Controller, as it's much easier than trying to configure it through the file servers command line.

### Management Components used
* Server Manager on a domain controller
* DHCP, installed through Server Manager
* Remote Server Administration Tools, DHCP Server Tools through Server Manager

### Steps
1. Go to Server Manager
2. Click manage, and then Add Roles and Features
3. Select what ever server you want to be the DHCP server
4. Click DHCP Server in Server Roles
5. Next until the install
6. Click "Complete DHCP configuration"
7. Select commit
8. Go back to Add Roles and Features
9. Select the ACTIVE DIRECTORY server or whatever server you want to configure it
10. Select DHCP in Tools
11. Select the server you want as the DHCP server
12. Right click IPv4 and select New Scope
13. Name it whatever you want
14. Select the range you want to pull ips from
15. Next until you get to the lease duration, and select your duration
16. Select yes you want to configure
17. Enter the default gateway in the Router tab
18. Enter the DNS in the Domain Name tab
19. Select Finish and configure your workstation for DHCP!