* Link to [Lab02](https://docs.google.com/document/d/1gS9kXPXjclvNqM-MEO2tTfJi_n8D4Hnp9uOMcqDf_I8/edit#heading=h.2ijma45asmp2)
* Setting up a DNS server. Your [[OpnSense]] FW and wk01 should be set up already.
* In server manager, go to Local Server and set the Ethernet0 settings, time, and then click yes when prompted for the Discovery option
* Rename computer to ad01-aaronleach (or whatever you need it to be) and restart
* Make sure your computer name is correct and that you can ping google.com in PowerShell
* Install the ADDS role
    * Manage, Add Roles and Features, Active Directory Domain Services, Add Features, Restart destination server, yes
* Promote the DNS Server [[DNS Promotion]]
* Create [[A and PTR Records]]
* Add the named domain users (aaron.leach and aaron.leach-adm)
* Set wks01's DNS to ad01's address
* Go to name the computer and make sure it is wks01-aaron and then add aaron as the domain then restart