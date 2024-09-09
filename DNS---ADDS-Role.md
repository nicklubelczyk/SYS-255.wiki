###  Server Manager:
Management console used to control and configure the server of a domain. Very important program included in Windows Server. Basically the one stop shop for everything you'd want to do on your server.

### Things We Used In Server Manager During This Lab:
* Active Directory Domain Services - Used to create the domain and the DNS for it.
* DNS Manager - Used to configure the DNS of a domain, we used it to add A records, Forward Lookup Zones, and Reverse DNS/Reverse Lookup Zones. 
* Active Directory Users and Computers - Used to add new users and computers to the domain, we used it to make domain admin account and non-admin account for me. Also can be used to reset user's passwords if needed.

### New commands used:
* nslookup

### Old commands learned but still important:
* hostname
* whoami
* ping

### Helpful Things to Remember:
* When setting up a domain, Your DNS server points to 127.0.0.1 instead of your default gateway!
* Anytime you want to add a new system to the domain, make sure the DNS points to the server!!!
* Once a pc is added to the domain, there are now going to be 2 different types of credentials: Local and Domain. Local credentials are logins that only work on that pc, while domain can be used on any pc that is connected to the domain.