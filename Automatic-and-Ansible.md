* Link to [lab](https://docs.google.com/document/d/1-u8_N5nHMSmyXe9ZNLX6zxYon4WXxQjeyp0wT7TuJeI/edit#heading=h.c7ng5qno9k1v)
# Setting up boxes
* IP, DNS records, Sudo user the whole nine yards
* Controller(ip - .90) is Ubuntu and Ansible boxes(ips - .91&.92) are centos7
* For ubuntu make sure you use _adduser_ and not _useradd_
* Also link to configured [Netplan file](https://github.com/aaronleach26/Tech-Journal/blob/master/SYS265/linux/50-cloud-init.yaml)
# Ansible
* To install ansible user _sudo apt-add repository ppa:ansible/ansible_ then _sudo apt-get update_ commands
* Then _sudo apt-get install sshpass ansible -y_, _sudo pat-get install python-pip python-setuptools -y_, and _sudo pip install wheel pywinrm pywinrm[kerberos]_ commands
* Make users named "deployer" on each machine and make them able elevate to root without password
* Make file in /etc/sudoers.d directory that looks like [this](https://github.com/aaronleach26/Tech-Journal/blob/master/SYS265/controller01/sys265)
* Make an rsa key with _ssh-keygen -t -C "sys265"_ and copy it to ansible01 and ansible 02 with _ssh-copy id -i ~/.ssh/mykey deployer@ansible01_ and repeat for ansible02
* You should now be able to ssh into anidble01 and andible02 without a password from controller
* Make a directory hierarchy as seen [here](https://github.com/aaronleach26/Tech-Journal/tree/master/SYS265/controller01/anisble) just make the directories and the inventory.txt file, the rest will come later
* make sure you can ping the hosts in inventory.txt with _ansible all -m ping -i inventory.txt_
* you can use any command line command, for example _ansible all -m pwd -i inventory.txt_
* Make a [webmin] group in inventory.txt
* You can ping just a group with _ansible webmin -m ping -i inventory.txt_
# Webmin
* To start the webmin playbook install user the command _ansible-galaxy install semuadmin.webmin -p roles/_
* Make a file called _webmin.yml_ and configure it like [this](https://github.com/aaronleach26/Tech-Journal/blob/master/SYS265/controller01/anisble/roles/webmin.yml)
* Execture the playbook with _ansible-playbook -i inventory.txt roles/webmin.yml_
* From mgmt01 you hsould be able to navigate to ansible02-aaron.aaron.local:10000 and logint the wemin web interface
# Prometheus
* Information about Prometheus at [Ansible Galaxy](https://galaxy.ansible.com/)
* Install Prometheus with _ansible-galaxy install cloudalchemy.prometheus -p roles/_
* Configure the playbook like [this](https://github.com/aaronleach26/Tech-Journal/blob/master/SYS265/controller01/anisble/roles/prometheus.yml)
* Execute the playbook with _ansible-playbook -i inventory.txt roles/prometheus.yml_
* Open the firewall port 9090 on ansible01 and log into the webinterface at http://ansible01-aaron.aaron.local:9090
# Windows
* On Powershell run as Administrator on mgmt01
* Use _wget https://raw.githubusercontent.com/ansible/ansible/devel/examplescripts/ConfigureRemotingForAnsible.ps1 -outfile ansible.ps1_ to get a single ansible file from the repository
* Run the script with _Unblock-File .\ansible.ps1_ then _.\ansible.ps1 -Verbose_ you should get a message that ends with "PS Remoting has been successfully configured for Ansible"
* Add mgmt01 to the iventory.txt file on controller under the [windows] group and add the varibles as seen in [inventory.txt](https://github.com/aaronleach26/Tech-Journal/blob/master/SYS265/controller01/anisble/inventory.txt)
* You should now be able to ping mgmt from controller with _ansible windows -i inventory.txt -m win_ping --ask-pass_
# Win_chocolatey
* Playbook looks like [this](https://github.com/aaronleach26/Tech-Journal/blob/master/SYS265/controller01/anisble/roles/win_chocolatey.yml)
* Execute playbook with _ansible-playbook -i inventory.txt roles/windows_software.yml --ask-pass_
* You can uninstall if you change the state from "present" to "absent"
* You can see available packages at [win_chocolatey](https://chocolatey.org/)