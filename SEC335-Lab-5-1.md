# Metasploit - MySQL

### How to initialize
* First start postgresql `sudo service postgresql start`
* To initialize Metasploit type `sudo msfdb init`
* Then to start the console type `msfconsole`
* Use the `help` command to see the man page

### How to search
* To search just use `search`
* `search -h` is to get to the search help menu

### Configure modules
* Once you have a module from the search you want to choose use `use [module number]`
* Once it is selected `info` to see the requirements and options for a module
* To set parameters use `set [parameter category(EX:RHOSTS)] [parameter value(192.168.80.128)]`
* To see payload menu use `show payloads`
* To set payloads use `set payloads [payload path]`
* Use `exploit` or `run` to run exploit

### Issues and steps to resolve them
* Make sure you know the payload that you are using, different payloads can help you in different ways
* You can always Google exploits if you need to find some