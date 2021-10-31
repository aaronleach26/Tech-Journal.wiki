# AWS Ubuntu Peer
* Use instance  
`Ubuntu Server 20.04 LTS (HVM), SSD Volume Type - ami-09e67e426f25ce0d7 (64-bitx86) / ami-00d1ab6b335f217cf (64-bit Arm)`
* t2 micro
* default instance details
* Create a key pair
* SSH into AWS-peer  
```
chmod 400 Desktop/aws-sec440-f21.pem
ssh -i Desktop/aws-sec440-f21.pem ubuntu@ec2-3-88-197-168.compute-1.amazonaws.com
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
* 

## Configure xubuntu-lan as a peer on aws-ubuntu-peer

## Configure aws-ubuntu-peer as a peer on xubuntu-lan

## Inbound Rules on AWS

## Save Configurations on aws and xubuntu-lan

# Conectivity Tests
## SSH from AWS to xubunt-lan

## xubuntu-lan to aws-peer over an arbitrary port

## aws to rocky via xubuntu-lan forwarding
### Configuration Requirements