In this lab I configured my Linux server by connecting to the domain, creating a new admin user, and accessing it's command line remotely using SSH. This lab would be good to go back to if I forgot linux fundamentals.

### nmtui
Used to configure the network of the linux machine, very useful and better than doing it by commands!!! By running nmtui in the command line you get a GUI where you can add IP address, gateway, dns, domain, and even change your hostname.


### Commands We Learned:
* useradd - create new user
* passwd - create or change a user password
* usermod -aG wheel - add a user to administrators or "wheel"
* cd - change directory
* SSH - to remote in to the linux machine command line

### New Linux Commands:
* chmod - allows you to change the permissions of files or directories. You can choose what groups or users have read and/or write permissions.
* df - shows your disk usage. useful to see how much space each of your files and directories take up.
* rsync - syncs the files and folder between 2 inputted directories. Really cool that a syncing software is bundled into Linux.



### Problems I Occurred During This Lab
Do NOT used firefox on vcenter!!!! When I connected to my linux machine on vcenter it would read "SHIFT + 2" as a @ symbol and instead just inputted it as 2. When connecting to server's use chrome or edge or anything other than firefox!