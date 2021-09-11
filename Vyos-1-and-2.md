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
### Set Nat source rules  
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

```
### SSH Listener  
``  
### Nat destination HTTP
```

```

## VRRP
### LAN
```

```
### WAN
```

```

# Vyos 2


# Configuration files
* Vyos1
* Vyos2