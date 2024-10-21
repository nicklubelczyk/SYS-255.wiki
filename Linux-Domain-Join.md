### AD Credentials: Linux vs. Windows
While Windows has both local credentials and domain credentials, Linux only has local accounts. This means in order to have universal domain credentials between Linux machines, you need to set up a service to grab the credentials from a Windows ADDS server. In this lab, we complete this by using realmd.

### How to Join a Linux PC to a Domain
1. install realmd, by running 
sudo yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd

2. join the domain by running
realm join --user="DOMAINUSERNAME" DOMAIN.local

3. Type in the user's password

4. The computer is now on the domain!