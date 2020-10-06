# NAT PAT

### Configure NAT
* Configure the routing and interfaces as seen in [[Lab 5-1]]
* Assign the inside and outside interfaces

### Configure PAT
* First make an address pool with `ip nat pool [Pool name] [IP for pool] netmask [Netmask of IP]`
* Create access list that permits public pool with `access-list 1 permit [ips permited to view private IP] [Netmask Host ID (/24 is 0.0.0.255)]`
* Assign the pool with `ip nat inside source list 1 pool [pool name] overload`
* Overload is needed when there is a large number of clients that can use the IP
* Try to connect from multiple sources to generate the NAT Table
* To view NAT Table use `ip nat translations`