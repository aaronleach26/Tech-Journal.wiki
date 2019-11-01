* First type _firewall-cmd --list-all_ to see what port and services are open
* To add a port type _firewall-cmd --permanent --add-port=portid[-portid]/protocol_
* To add a service _firewall -cmd --permanent --add-service=dhcpd_
* Then type _firewall-cmd --reload_