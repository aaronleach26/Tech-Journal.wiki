* Link to [Lab04](https://docs.google.com/document/d/1xNNudD7ch0pSXqaX4MQz4uvHGico4nzwpXnDekzWbws/edit)
* For starters, if you do not want to use the Windows Powershell SSH on your ad01 then check about [[Installing PuTTY]]
* First, install the dhcp as a elevated user using "sudo yum install dhcp" and entering your sudo password
* Next, use "sudo -i" to become an elevated user for a period of time and open the dhcp configuration file with nano
* The command for this is "nano /etc/dhcp/dhcpd.conf"
* Under the comments in the file type 
"subnet 10.0.5.0 netmask 255.255.255.0 {
     option routers 10.0.5.2;
     option subnet-mask 255.255.255.0;
     option domain-name "aaron.local";
     option domain-name-servers 10.0.5.5;
     range 10.0.5.100 10.0.5.150;"
* Then use Ctl+X and then 'Y' to exit and save the file
* Start the dhcp with "systemctl start dhcpd" and check its status with "systemctl status dhcpd"
* Configure the firewall to allow dhcp requests using "firewall-cmd --add-service=dhcp --permanent" and "firewall-cmd --reload"
* Exit your elevated state with "exit" and then load up wks01 to re-configure the network
* In your IPv4 settings, change to "Obtain an IP address automatically" and "Obtain DNS server address automatically"
* If you run an "ipconfig /all" your "DHCP Enabled" should be "Yes" and your DNS Server should be 10.0.5.3
* To set a default and max lease time on your server in the dhcp config file enter 
“default-lease-time		3600;
max-lease-time		14400;”