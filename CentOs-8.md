* Link to [CentOs 8 Lab](https://docs.google.com/document/d/1TGJW3ndQT-wFh2MHw3CgGWAoLpQfIjlooXIeE1pUcxI/edit?usp=sharing)
* First set up the box with network config and a name and disable ssh root and the works. Specs: Name - "test-aaron", Ip - 10.0.5.123, everything else is the same as the rest of the boxes.
* Now we gotta use nmcli to change the ip again to 10.0.5.234. Type _nmcli con mod "ens192" ipv4 .addresses "10.0.5.234/24"_.
* Then turn in networking off and back on again with _nmcli networking off_ and _nmcli networking on_ and everything should work
* Now to enable cockpit, type _systemctl enable --now cockpit.socket_ then _systemctl start --now cockpit.socket_
* Then open the firewall on port 9090 for tcp
* You should hypothetically be able to access the cockpit web dashboard from wks01 or mgmt01 if you use a web browser and go to 10.0.5.234 on port 9090
* Then join the Linux box to the domain - [[Linux Domain Join]]
* Use root to add aaron.leach-adm to the wheel group
* Then to add a dashboard to cockpit on CentOs use _yum install -y cockpit-dashboard_ and start that service.
* From the dashboard on the web interface you can add any other servers you want to manage as long as they are in your known hosts for ssh
# Terms or Topics
* nmcli
* Cockpit
* CentOs 8