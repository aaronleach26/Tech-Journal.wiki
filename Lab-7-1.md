# OSPF Configuration 

* On each router enter configure mode
* Use `router ospf [instance number (usually 1)]` to enter the OSPF configure
* Then `network [network address] [wildcard mask] area 0`
* Do this for each subnet connected to the router
* EX: `router ospf 1`
 then `network 172.16.5.0 0.0.0.255 area 0`
* If you have a multi-layer switch make sure to configure ospf on it as well for the vlans