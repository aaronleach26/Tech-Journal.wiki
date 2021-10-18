Problem 1: MySQL traffic is not encrypted

Solution 1: The traffic from MySQL is not encrypted which leaves it vulnerable to be viewed on the network. A solution to this issue is to change the configurations to include encryption and install necessary packages.

Problem 2: All traffic is allowed through the firewalls

Solution 2: To solve this issue I would nee to implement firewall zones to segment the network. This would allow me to control the traffic not only going into my network as whole, but also between the subnets themselves.

Problem 3: Default ports are used for services

Solution 3: Changing the default ports on the services would help mitigate against attacks. It will hide the services from some attackers and malware who target the default ports.