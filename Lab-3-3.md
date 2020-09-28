# DHCP Server in Packet Tracer

### How to create pools
* Go to the "Services" tab on the DHCP Server
* Turn the DHCP service to "on"
* Fill out the information (default gateway, dhcp server, etc.)
* Click "add" to add the server pool to the list

### Working with serverPool
* The "serverPool" pool is there by default and cannot be removed
* Just use it for the default or first pool

### Assigning ip helper addresses
* On the main server, go to the CLI
* Select the first vlan interface with `interface vlan 100`
* Type `ip helper-address [dhcp server IP]`
* Repeat these steps for each vlan

### Any issues you encountered
* Pay attention to the commands and information you fill out, one fat fingered command could make the whole system not work