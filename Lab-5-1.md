# Static NAT

### Setting NAT interfaces
* This can be done from the CLI. Start by entering enabled then configure mode.
* Choose your first interface and set the IP with `interface [interface]` then `ip address [IP address] [netmask (255.255.255.255 format)]`
* Type `no shutdown` then exit that interface
* Do this for both interfaces on all routers
* Then configure routing by entering enabled and configure mode
* Use `ip route [IP of network] [netmask (255.255.255.255 format)] [next hop IP]`
* Do this on both routers

### Commands for Static NAT with example
* Need to set Inside and Outside NAT interfaces
* Select the interface for inside and then use `ip nat inside` and exit
* Select the interface for outside and then use `ip nat outside` and exit
* Then create a static rule with `ip nat inside source static [Private IP of system] [public IP of system]`

### Example
* `interface fastEthernet 0/0`
* `ip nat inside`
* `exit`
* `interface serial 0/0/0`
* `ip nat outside`
* `exit`
* `ip nat inside source static 10.0.0.2 50.0.0.1`