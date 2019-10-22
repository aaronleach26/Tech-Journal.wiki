* Setup a username and password - Local admin
* Use _sconfig_ to bring up the Networking tools - use this to set up your Ip, Subnet Mask, Defualt Gateway, and DNS Server
* hostname = FS01-aaron
Domain = aaron.local (FQDN = fs01.yourdomain.local)
ip = 10.0.5.8
netmask = 255.255.255.0
gateway = 10.0.5.2
DNS = 10.0.5.6
* Then join server to your domain
* Restart the server
* Once it reboots, login in using your domain admin creds (aaron.leach-adm) and Sign in to: aaron.local
* On FS01 enter _netsh advfirewall firewall set rule group=”Remote File Server Resource Manager Management” new enable=yes_ to open the firewall for managing the File Server
* Connect to FS01 on AD by using File Server Resource Manager
* Then [[Creating a Group Policy to Map]]