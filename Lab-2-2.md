### NMAP command used for Host Discovery (Step 1) and want the parameters mean
* `nmap [target IP or network]`
* EX: `nmap 192.168.4.240/28`

### -iL, -sV, -p, and -O parameters
* -iL directs to a file for targets
* EX: `nmap -iL targetfile`
* -sV checks the service running on a port
* Will check and tell you what service is running even on non-standard ports
* EX: `nmap 192.168.4.241 -sV -p-`
* -p dictates the ports that are scanned
* -p- is all ports, -p-10000 is 1-10000
* EX: `nmap 192.168.4.241 -p-` will scan 192.168.4.241 on all ports
* -O is os detection, used to make a best guess on the OS of a target
* Usually you want to limit the times it tries so try adding `--max-os-tries [number of tries]`
* EX: `nmap 192.168.4.241 -O --max-os-tries 1`

### Troubleshooting
* The man page is your friend. Use it.

### fping
* pings a range of IPs
* EX: `fping 192.168.4.241`
* -g generates a list or range of hosts to use
* EX: `fping -g 192.168.4.241 192.168.4.255` or `fping -g 192.168.4.240/28`
* -f lets you read from a file
* EX: `fping -f targets`