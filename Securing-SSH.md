* First, to block root login from ssh login on Centos you need to login you account on the server
* _sudo -i_ into the root privileges and access the file /etc/ssh/sshd_config with a text editor (nano or vim)
* Then, edit the file that says _#PermitRootLogin yes_ to _PermitRootLogin no_
* Exit and save the file
* Restart the sshs with _systemctl restart sshd_
* The root should be unable to remotely login now with ssh