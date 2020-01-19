* Link to [Lab00](https://docs.google.com/document/d/1JdoUgWs7obDHrJfRAtmzxTBbNifgAnoJHji9P9-tCOo/edit#heading=h.5ffj8lw77qji)
* Link to [[SYS255-F19]] that goes over most of the material
# Steps
* First, set up your pfSense firewall and work station. Link to OpnSense firewall setup tech journal -- [[Lab01]]
* Next, Setup AD with _sconfig_ then enter the configure settings. Make sure to set Windows Update to Manual
* Install AD on Server Core with _Install-WindowsFeature AD-Domain-Services -IncludeManagementTools_ and _Install-ADDSForest -DomainName aaron.local_ and run through the install prompts
* Join work station to the domain
* configure the network settings on MGMT01 and rename it and join it to the domain
* Install "Remote Server Administration Tools", "Role Administration Tools", "AD DS and AD LDS Tools", "DHCP Server Tools", "DNS Server Tools", and "File Services Tools" on MGMT01.
* Add AD01 server to the list of managed servers and add two users. One Domain Admin and one normal.
* Add the DNS A record for fw01-aaron and make the DNS Reverse Lookup Zone with PTR records. Link to DNS lab tech journal -- [[A and PTR Records]]