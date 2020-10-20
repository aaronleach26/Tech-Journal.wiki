# BGP Configuration

* On each router go into configure mode
* Use `router bgp [AS number (different for each router)]` to enter the BGP configure
* MAKE SURE YOU ASSIGN A DIFFERENT NUMBER TO EACH ROUTER
* Next `neighbor [neighbor ip] remote-as [AS number of neighbor]`
* Then `network [network address] mask [netmask]`
* Do this for each subnet connected to the router
* EX: `router bgp 1`
 then `network 172.16.5.0 mask 255.255.255.0`

### Configuration on OSPF Router
* Set default route to ISP ip `ip route 0.0.0.0 0.0.0.0 [Default Gateway]`
* In OSPF configure on router use `default-information originate` to send default route to other routers
* In BGP config use `redistribute ospf 1` to send the OSPF routes out