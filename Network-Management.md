* Link to [Network Management Lab](https://docs.google.com/document/d/1P1arHHwAEn2kYKtR7qJ7DUB0KMely3BDVmUIxsSHXp0/edit#)
* First set up web01 server
* To enable snmp on pfsense, go to the pfsense configuration page on wks01 and click "Enable"
* Also make sure to fill out your community string and then restart the service
* Set up nmon01 (10.0.5.11, gateway, DNS, hostname, DNS record, sudo user, the works)
* Install snmp on nmon01 with _sudo yum install net-snmp-utils_
* Add the snmp service to nmon 01 on the firewall (firewall-cmd)
* _snmpwalk -Os -c [Community Sting] -v2c [target hostname] system_
* install Snmp Server on web01 with _sudo yum install net-snmp-utils net-snmp_
* Make a copy of the snmp.conf file and then change the old on to only have four lines - 
"com2sec myNetwork 10.0.5.0/24 [your community string]
group myROGroup v2c myNetwork
view all included .1 80
access myROGroup "" any noauth exact all none none"
* Enable and start the service (systemctl) as well as open the port or service (firewall-cmd)
* Install Snmp Service on ad01 using the "Add Roles and Features" options from mgmt01's Sever Manager
* On ad01's powershell use _Set-NetFirewallRule -DisplayGroup "Remote Event Log Management" -Enabled True_ to enable Remote Snmp management from mgmt01
* Ad01's SNMP Service Properties from mgmt01 - Security tab then add nmon01 and the community string and restart snmp on ad01
* You should now be able to use _snmp -Os -c [community string] -v2c [target hostname] | wc -l_ to see how many lines the snmp query will return
* To run a tcpdump on the snmp service and listen in use _sudo tcpdump -i ens192 port 161 -c10 -AAA_
# Terms or Topics
* Log Centric systems
* Management Information Base
* SNMP Trap/Inform