* https://linuxhint.com/how-to-install-and-configure-haproxy-load-balancer-in-linux/
* https://upcloud.com/community/tutorials/haproxy-load-balancer-ubuntu/
* https://medium.com/@abhilashkulkarni340/vrrp-and-4-simple-steps-to-set-it-up-on-ubuntu-454c46abb3b4
# HA 1 and 2
## Networking
### Network Adapters
* Network Adapter 1 = SEC440-01-OTP
### Address
* 10.0.6.11/24

## Configuration
### Netplan
* Edit the Netplan config file
`sudo vi /etc/netplan/00-installer-config.yaml`
* Change file to include static IPs
```
network:
  ethernets:
    ens160:
            addresses:
                    - 10.0.6.12/24
            gateway4: 10.0.6.1
            nameservers:
                    addresses: [10.0.6.1]
  version: 2
```

## HA Proxy
### Install haproxy
* First update apt
`sudo apt update`
* Install haproxy
`sudo apt install haproxy -y`
### Configure Load Balancing
* Edit haproxy configuration file
`sudo vi /etc/haproxy/haproxy.cfg`
* Enter at end of config file
```
frontend web-frontend
      bind *:80
      mode http
      default_backend web-backend

backend web-backend
      balance roundrobin
      server web-server1 10.0.5.100:80 check
      server web-server2 10.0.5.101:80 check
```
* Restart haproxy
`sudo systemctl restart haproxy`
* Check the status of haproxy
`sudo systemctl status haproxy`

## HA box Redundancy
### Install Keepalived
`sudo apt install keepalived`

### Edit Keepalived Configuration File
* Keep in mind that you will need to create the file
`sudo vi /etc/keepalived/keepalived.conf`
* Add to file
```
vrrp_instance VI_1 { 
    interface ens160 
    state MASTER 
    virtual_router_id 20 
    priority 200
    advert_int 2 
    unicast_src_ip 10.0.6.11 #IP of this device 
    unicast_peer{ 
        10.0.6.12 #IP of peer device 
    } 

    virtual_ipaddress { 
        10.0.6.10 dev ens160 label ens160:vip 
    }
}
```