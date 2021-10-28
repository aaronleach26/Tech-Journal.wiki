# Vyos
* Make sure you are in config mode
* Delete vrrp  
`delete high-availability vrrp`
* Change ethernet addresses  
```
delete interfaces ethernet eth1 address
set interfaces ethernet eth1 address 10.0.5.1/24
delete interfaces ethernet eth2 address
set interfaces ethernet eth2 address 10.0.6.1/24
```
* Change DNS  listen-address to reflect Vyos1 IP and remove virtual IP
```
delete service dns forwarding listen-address 10.0.17.101
set service dns forwarding listen-address 10.0.17.11
```
* Change port forwarding rule from HA to Rocky  
```
delete nat destination rule 15 translation address
set nat destination rule 15 translation address 10.0.6.100
delete nat destination rule 15 description
set nat destination rule 15 description "Port forward HTTP to Rocky"
```
* commit and save configurations
# Rocky
* Use nmtui to network box
* Install and start nginx  
```
sudo yum install nginx
sudo systemctl start nginx
```
* Enable http traffic through firewall
```
firewall-cmd --permanent --add-service=http
firewall-cmd --reload
```


# xUbuntu-wan
* Use nmtui to change gateway from Virtual IP to Vyos1 IP