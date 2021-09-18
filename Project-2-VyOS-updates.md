# Vyos 1 Updates
## Adding OPT Interface
```
set interfaces ethernet eth2 description "OPT"
set interfaces ethernet eth2 address 10.0.6.2/24
```
## VRRP
```
set high-availability vrrp group SEC440-LAN interface eth2

set high-availability vrrp group SEC440-LAN preempt-delay 10

set high-availability vrrp group SEC440-LAN priority 200

set high-availability vrrp group SEC440-LAN virtual-address 10.0.6.1/24

set high-availability vrrp group SEC440-LAN vrid 20

```
## DNS and NAT Destination Rule
```
set service dns forwarding listen-address 10.0.6.1
set service dns forwarding allow-from 10.0.6.0/24
set nat destination rule 10 translation address 10.0.6.10
```
## NAT Masquerading
```
set nat source rule 20 description "NAT from OPT to WAN"
set nat source rule 20 outbound-interface eth0
set nat source rule 20 translation address masquerade
set nat source rule 20 source address 10.0.6.0/24
```

# Vyos 2 Updates
## Adding OPT Interface
```
set interfaces ethernet eth2 description "OPT"
set interfaces ethernet eth2 address 10.0.6.3/24
```
## VRRP
```
set high-availability vrrp group SEC440-LAN interface eth2

set high-availability vrrp group SEC440-LAN preempt-delay 10

set high-availability vrrp group SEC440-LAN priority 100

set high-availability vrrp group SEC440-LAN virtual-address 10.0.6.1/24

set high-availability vrrp group SEC440-LAN vrid 20

```
## DNS and NAT Destination Rule
```
set service dns forwarding listen-address 10.0.6.1
set service dns forwarding allow-from 10.0.6.0/24
set nat destination rule 10 translation address 10.0.6.10
```
## NAT Masquerading
```
set nat source rule 20 description "NAT from OPT to WAN"
set nat source rule 20 outbound-interface eth0
set nat source rule 20 translation address masquerade
set nat source rule 20 source address 10.0.6.0/24
```

## Configuration Files
* [VyOS 1](https://github.com/aaronleach26/Tech-Journal/blob/master/SEC440/Week02/config3.txt)
* [VyOS 2](https://github.com/aaronleach26/Tech-Journal/blob/master/SEC440/Week02/config1.txt)