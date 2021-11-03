# AWS Ubuntu Peer
* Use instance  
`Ubuntu Server 20.04 LTS (HVM), SSD Volume Type - ami-09e67e426f25ce0d7 (64-bitx86) / ami-00d1ab6b335f217cf (64-bit Arm)`
* t2 micro
* default instance details
* Create a key pair
* SSH into AWS-peer  
```
chmod 400 Desktop/aws-sec440-f21.pem
ssh -i Desktop/aws-sec440-f21.pem ubuntu@ec2-54-221-11-26.compute-1.amazonaws.com
```

# Wireguard VPN Installation
* install Wireguard on both machines
``` sudo apt-get update
sudo apt-get install wireguard 
```
* create keypair on both machines  
```sudo -i
cd /etc/wireguard
umask 077; wg genkey | tee privatekey | wg pubkey > publickey
```

## Configuration
* Set configuration on AWS-peer
```
ip link add wg0 type wireguard
ip addr add 10.0.101.1/24 dev wg0
wg set wg0 private-key privatekey
wg set wg0 listen-port 51900
ip link set wg0 up
```
* Set configuration on xUbuntu-LAN
```
ip link add wg0 type wireguard
ip addr add 10.0.101.2/24 dev wg0
wg set wg0 private-key privatekey
wg set wg0 listen-port 51900
ip link set wg0 up
```

## Configure xubuntu-lan as a peer on aws-ubuntu-peer
* Insert xubuntu-lan public key into command  
`wg set wg0 peer [INSERT KEY HERE] allowed-ips 10.0.101.2/32 endpoint 10.0.5.6:51900`  

## Configure aws-ubuntu-peer as a peer on xubuntu-lan
* Insert AWS-peer public key into commmand  
`wg set wg0 peer [INSERT KEY HERE] allowed-ips 10.0.101.1/32 endpoint ec2-54-221-11-26.compute-1.amazonaws.com:51900`

## Inbound Rules on AWS
* Add rule to security group made with instance
* Custom UDP
* Port 51900

## Save Configurations on aws and xubuntu-lan  
`wg showconf wg0 | tee /etc/wireguard/wg0.conf`

# Conectivity Tests
## SSH from AWS to xubuntu-lan  
`ssh champuser@10.0.101.2`

## xubuntu-lan to aws-peer over an arbitrary port
* On AWS-peer  
```
mkdir test
cd test
echo "test for port 8888" > index.html
python3 -m http.server 8888
```
* On xubuntu-lan  
```
curl http://10.0.101.1:8888
```

## aws to rocky via xubuntu-lan forwarding
### Configuration Requirements
* Add 10.0.6.0/24 to AWS-peer wg0.conf AllowedIPs
* Insert Post up and Post down  
```
PostUp = iptables -A FORWARD -i %i -j ACCEPT; iptables -A FORWARD -o %i -j ACCEPT; iptables -t nat -A POSTROUTING -o ens160 -j MASQUERADE
PostDown = iptables -D FORWARD -i %i -j ACCEPT; iptables -D FORWARD -o %i -j ACCEPT; iptables -t nat -D POSTROUTING -o ens160 -j MASQUERADE
```
* On xubuntu-lan turn on forwarding
```
sysctl -w net.ipv4.ip_forward=1
sysctl -p
```
* curl 10.0.6.100 from AWS-peer

# xubuntu-lan wg0.conf  
```
[Interface]
ListenPort = 51900
PrivateKey = [xubuntu-lan private key]
Address = 10.0.101.2
PostUp = iptables -A FORWARD -i %i -j ACCEPT; iptables -A FORWARD -o %i -j ACCEPT; iptables -t nat -A POSTROUTING -o ens160 -j MASQUERADE
PostDown = iptables -D FORWARD -i %i -j ACCEPT; iptables -D FORWARD -o %i -j ACCEPT; iptables -t nat -D POSTROUTING -o ens160 -j MASQUERADE
[Peer]
PublicKey = [AWS public key]
AllowedIPs = 10.0.101.1/32
Endpoint = ec2-3-88-197-168.compute-1.amazonaws.com:51900
PersistentKeepAlive = 25
```

# aws-peer wg0.conf  
```
[Interface]
ListenPort = 51900
PrivateKey = [AWS-peer private key]
Address = 10.0.101.1
PostUp = iptables -A FORWARD -i %i -j ACCEPT; iptables -A FORWARD -o %i -j ACCEPT; iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
PostDown = iptables -D FORWARD -i %i -j ACCEPT; iptables -D FORWARD -o %i -j ACCEPT; iptables -t nat -D POSTROUTING -o eth0 -j MASQUERADE
[Peer]
PublicKey = [xubuntu-lan public key]
AllowedIPs = 10.0.101.2/32, 10.0.6.0/24
Endpoint = 10.0.5.6:51900
```

## Other
* [[Wireguard Reflection]]