* This file will show the basics of linux file permissions such as how to create users, create groups, add group members and adjust the rwx directory and file permission for user, groups and other
* To create a user use the _useradd "username"_ command and then _passwd "username"_ command to set the password
* To create a group use the _groupadd "group name"_ command
* To add a user ot a group use the _usermod -aG "directory name" "user name"_
* To adjust the rwx directory and file permission for user, groups and other you need to be either root or the owner of the file or directory
* To adjust rwx using octets the _chmod "octet" "File or directory name"_ where the "octet" are the desired permissions
* The octet order is owner, group, then other. The number in the octet for each section is the sum of the desired permissions. (read-4, write-2, execute-1)
* To adjust rwx the other way user the _chmod u+"rwx" g+"rwx" o+"rwx" "File or directory name"_ where "rwx" are the desired permission for that group. (u-user, g-group, o-other)
* To take permissions away from a user, group, or other use _chmod u-"rwx"_