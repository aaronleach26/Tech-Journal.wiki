* **"List five common Linux directories and briefly state their purpose?"**
* / - The root directory; start of the whole directory tree,
/bin - Directory of executable programs; used to bring the system up or repair it,
/boot - Static files for the boot loader; boot files only in this directory,
/dev - Directory for device files; physical device references,
/etc - Local configuration files; has sub-directories for larger software


* **"Which command would you use to change directories to /etc/sysconfig/network-scripts/?"**
* cd /etc/sysconfig/network-scripts/

* **"Figure out how to create a directory called "assignment" within your /home/yourname/sys255 directory.  What command would you use to copy the /etc/hosts file to your new directory?"**
* cp /etc/hosts ~/sys255/assignment

* **"What are the two major text editors used in Linux?"**
* Nano and Vim.

* **"Which file contains a list of user accounts in Linux?  Use the cat command to provide a screenshot of the contents of this file."**
* the file _passwd_ holds all the user accounts. _cat passwd_ would display it.


* **"Which command would you use to create a user account named champlain and set its password."**
* _sudo useradd champlain_ and _sudo passwd champlain_

* **"Which command is used to search for words or files as a pipe ("|") after a command (example: command : ______ search)."**
* the command would be _grep champlain passwd_ if you were searching the files for the user champlain's info.

* **"In your own words, please list out the process for setting a static IP address on CentOS Linux  (you did this in the lab and it is documented in the video and the wiki links)  Provide a link to your tech journal article."**
* [[Lab03]]

* **"What is a shell in Linux?"**
* The shell in Linux is a program that takes in our commands and then sends it to the OS to be carried out. The Centos OS uses bash as its shell.

* **"What is the difference between su and sudo -i?"**
* The su command can switch you to any user and give you their permissions. The sudo -i command will make you another user for a period of time, usually root.

* **"You know parts of the command you want to use to accomplish something, yet need to know more about the command and what options there are first. Where can you look in Linux to find additional information about a specific command?."**
* Using _man ____ (command)_ will give you the manual page for said command.

* **"What command would you use (be specific) to find out who is logged into the computer right now."**
* The w command can be used to see who is signed in on the system at the moment and what they are doing.