# Subnet Design
## Commands to navigate different modes on a Cisco Switch/Router (enable, config t...) and how you know what mode you are in
* `enable` puts you into enable mode
* `config` puts you into configure mode
* `exit` exits you from whatever mode you are in
* If you are in config mode and altering an interface, you will go into `config-if`
* You can tell what mode you are in because on the command line it will say `Router(Mode you are in)#`
* To tell if you are in enable mode you will see a # instead of a > at the command line EX: Router> vs Router#

## Commands to create VLANS on switch
* `vlan database` to enter the vlan database
* `vlan 100 name student` to create a vlan named student with eh number 100 
* `interface range FastEthernet 0/x-y` to configure multiple ports at once
* 

## Setting access and trunk ports on switch
* Enter enable and config mode and select the interface
* `switchport mode trunk` to switch from access port to a trunk port

## Configure interfaces in "ranges"
* `ip routing` This turns on the multi-layering switches (only needs to be done on the layer 3 switch that is a vlan gateway)
* Select an interface with `interface vlan 100`
* `ip address 10.25.100.1 255.255.255.0` This will set the ip and netmask to the selected vlan interface