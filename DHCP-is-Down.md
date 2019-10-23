* This one was a **doozy** let me tell ya
* So first you want to add DHCP to FS and you want to add DHCP manager tools to AD
* **MAKE SURE YOU CAN AUTHORIZE THE DHCP SERVER**
* To troubleshoot this problem make sure you use the right creds, double check the tools downloaded, google the error, uninstall the DHCP role then reinstall, cry, and/or remove the server and reinstall it (last resort)
* One way to configure the DHCP on the FS is type _powershell_, then hold onto your seat
* Type _Add-DhcpServerv4Scope -Name "LabScope" -StartRange 10.0.5.150 -EndRange 10.0.5.200 -SubnetMask 255.255.255.0_
* Then type _Get-DHCPServerV4Scope_ and check the results
* ScopeID should be 10.0.5.0 if not type _Set-DhcpServerv4Scope -ScopeID 10.0.5.0_
* In AD right click on FS01 > DHCP Manager > IPv4 > Server Options
* Make sure the configuration is correct
* Then on wks02-aaron use _ipconfig /release_, _ipconfig /renew_, and _ipconfig /all_ to check to make sure it all works