### Windows File Server
Can be used to store files, but also backups and stream media off of depending on your needs. Kind of like a private local "cloud".

### New Command Used
sconfig - a command and "GUI" that can be used to config network settings through CMD in windows, especially when you have a server without a desktop environment.

### Other Types of Servers
So far in this class we've talked about ADDS and DNS servers, DHCP servers, and now file servers, but what other servers could a domain have? I did some research and here are a few.
* Web Servers
* Print Servers
* Email Servers
* Cloud Servers
* Database Servers

### How To Create a GPO for Shared Drive
1. Go to Group Policy Manager on the Active Directory Server.
2. Find the Organizational Unit you want to access the shared drive.
3. Right click and select the option "Create a GPO in this domain..."
4. Give it a name and create it.
5. Right click it and click edit.
6. Go to User Configuration, Preferences, Windows Settings, Drive Maps in that new window.
7. Right click and click New, then Mapped Drive
8. Select create, link the map directory, pick a drive letter, and apply and ok.