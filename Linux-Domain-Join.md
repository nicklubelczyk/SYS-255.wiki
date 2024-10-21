### How to Join a Linux PC to a Domain
1. install realmd, by running 
sudo yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd

2. join the domain by running
realm join --user="DOMAINUSERNAME" DOMAIN.local

3. Type in the user's password

4. The computer is now on the domain!