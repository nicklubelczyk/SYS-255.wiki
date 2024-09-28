### Group Policy
The users in your domain don't need to be all configured individually and under the same group, you can separate them and give them different permissions and policies
### OU or Organizational Units
Like smarter folders in Active Directory, allowing for more configuration. You can separate users and workstations into distinct groups and configure different policies for each group.
### Group Policy Objects
A set of configurations you can set and then apply to different users and workstations, like in this lab we used them to remove the recycling bin and disable last login

### Helpful Commands I learned:
* gpresult - show group policies through command line
* gpupdate /force - force group policies to update