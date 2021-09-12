# Vyos 1

## Networking
### Network Adapters
* Network Adapter 1 = SEC440-01-WAN
* Network Adapter 2 = SEC440-01-LAN-aaron.leach
### Address
* Eth0 = 10.0.17.11/24
* Eth1 = 10.0.5.2/24

## Configuration
### Set Interface Address
```
set interfaces eth0 address 10.0.17.11/24
set interfaces eth1 address 10.0.5.2/24
set interfaces eth0 description "WAN"
set interfaces eth1 description "LAN"
```  
### Set Hostname  
`set system hostname "vyos01-aaronl"`  
### Set Name Server  
`set system name-server 10.0.17.2`  
### Set Static route  
`set protocol static route 0.0.0.0/0 next-hop 10.0.17.2`  
### Set NAT source rules  
```
set nat source rule 10 description "NAT from LAN to WAN"
set nat source rule 10 source address 10.0.5.0/24
set nat source rule 10 outbound-interface eth0
set nat source rule 10 translation address masquerade
```  
### Set DNS forwarding  
```
set service dns forwarding allow-from 10.0.5.0/24
set service dns forwarding listen-address 10.0.5.1
set service dns forwarding allow-from 10.0.17.0/24
set service dns forwarding listen-address 10.0.17.101
```

## Port Forwarding
### Nat destination SSH
```
set nat destination rule 15 description "Port forward HTTP to Web01"
set nat destination rule 15 destination port 80
set nat destination rule 15 inbound-interface eth0
set nat destination rule 15 protocol tcp
set nat destination rule 15 translation address 10.0.5.100
```
### SSH Listener  
`set service listen-address 10.0.5.1`  
### Nat destination HTTP
```
set nat destination rule 20 description "Port forwarding SSH to Web01"
set nat destination rule 20 destination port 22
set nat destination rule 20 inbound-interface eth0
set nat destination rule 20 protocol tcp
set nat destination rule 20 translation address 10.0.5.100
```

## VRRP
### LAN
```
set high-availability vrrp group SEC440-LAN interface 'eth1'

set high-availability vrrp group SEC440-LAN preempt-delay '10'

set high-availability vrrp group SEC440-LAN priority '200'

set high-availability vrrp group SEC440-LAN virtual-address '10.0.5.1/24'

set high-availability vrrp group SEC440-LAN vrid '10'
```
### WAN
```
set high-availability vrrp group wangroup1 interface 'eth0'

set high-availability vrrp group wangroup1 preempt-delay '10'

set high-availability vrrp group wangroup1 priority '200'

set high-availability vrrp group wangroup1 virtual-address '10.0.17.101/24'

set high-availability vrrp group wangroup1 vrid '151'
```

# Vyos 2
## Networking
### Network Adapters
* Network Adapter 1 = SEC440-01-WAN
* Network Adapter 2 = SEC440-01-LAN-aaron.leach
### Address
* Eth0 = 10.0.17.71/24
* Eth1 = 10.0.5.3/24

## Configuration
### Set Interface Address
```
set interfaces eth0 address 10.0.17.71/24
set interfaces eth1 address 10.0.5.3/24
set interfaces eth0 description "WAN"
set interfaces eth1 description "LAN"
```  
### Set Hostname  
`set system hostname "vyos02-aaronl"`  
### Set Name Server  
`set system name-server 10.0.17.2`  
### Set Static route  
`set protocol static route 0.0.0.0/0 next-hop 10.0.17.2`  
### Set NAT source rules  
```
set nat source rule 10 description "NAT from LAN to WAN"
set nat source rule 10 source address 10.0.5.0/24
set nat source rule 10 outbound-interface eth0
set nat source rule 10 translation address masquerade
```  
### Set DNS forwarding  
```
set service dns forwarding allow-from 10.0.5.0/24
set service dns forwarding listen-address 10.0.5.1
set service dns forwarding allow-from 10.0.17.0/24
set service dns forwarding listen-address 10.0.17.101
```

## Port Forwarding
### Nat destination SSH
```
set nat destination rule 15 description "Port forward HTTP to Web01"
set nat destination rule 15 destination port 80
set nat destination rule 15 inbound-interface eth0
set nat destination rule 15 protocol tcp
set nat destination rule 15 translation address 10.0.5.100
```
### SSH Listener  
`set service listen-address 10.0.5.1`  
### Nat destination HTTP
```
set nat destination rule 20 description "Port forwarding SSH to Web01"
set nat destination rule 20 destination port 22
set nat destination rule 20 inbound-interface eth0
set nat destination rule 20 protocol tcp
set nat destination rule 20 translation address 10.0.5.100
```

## VRRP
### LAN
```
set high-availability vrrp group SEC440-LAN interface 'eth1'

set high-availability vrrp group SEC440-LAN preempt-delay '10'

set high-availability vrrp group SEC440-LAN priority '100'

set high-availability vrrp group SEC440-LAN virtual-address '10.0.5.1/24'

set high-availability vrrp group SEC440-LAN vrid '10'
```
### WAN
```
set high-availability vrrp group wangroup1 interface 'eth0'

set high-availability vrrp group wangroup1 preempt-delay '10'

set high-availability vrrp group wangroup1 priority '100'

set high-availability vrrp group wangroup1 virtual-address '10.0.17.101/24'

set high-availability vrrp group wangroup1 vrid '151'
```

# Configuration files
* [Vyos1](https://github.com/aaronleach26/Tech-Journal/blob/master/SEC440/Week01/config1.txt)
* [Vyos2](https://github.com/aaronleach26/Tech-Journal/blob/master/SEC440/Week01/config2.txt)