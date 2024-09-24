### How to create groups:
run "groupadd (group name)"

### How to add users to groups:
run "usermod -aG (username)"

### How to change which user owns the file or directory:
run "chown (username) (directory or file)"

### How to change what group the directory or file belongs to:
run "chgrp (group) (directory or file)"

### How to change file permissions for owner, group, and other users:
run "chmod (octal notation) (file)"
* You can find what octal notation by converting permissions to number value.
* Octal notation consists of a 3 digit number, each digit representing owner, group, and other from left to right respectively
* Read perms add 4, write perms adds 2, and execute perms add 1
* Add them all up for each of the 3 digits and input it in the command